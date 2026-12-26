> 本文由 [简悦 SimpRead](http://ksria.com/simpread/) 转码， 原文地址 [towerofhanoi.it](https://towerofhanoi.it/writeups/google-messages-rcs-rce/)

> How RCS messages lead to zero-click native code execution in Google Messages.

> **TL;DR**
> 
> A path traversal in Google Messages let a remote attacker use an RCS message to place controlled files outside the intended attachment directory. By abusing internal app mechanisms to make Google Messages trust and load those files, the attacker could obtain arbitrary code execution within the TinyScheme interpreter embedded in the app. Chaining this with a heap out-of-bounds write then escalated it to **zero-click native remote code execution** inside the Google Messages process. Google considered the exploitation technique novel, fixed the entry point, and changed how Google Messages works internally to break the chain.

1 Background
------------

### 1.1 RCS chats in Google Messages

[Rich Communication Services (RCS)](https://en.wikipedia.org/wiki/Rich_Communication_Services) is a GSMA messaging standard designed as a modern replacement for SMS and MMS. It supports features such as typing indicators, delivery and read receipts, group conversations, and high-quality media and file sharing. Google Messages exposes these features through what it calls RCS chats.

Where the device and network support it, Google Messages sets up RCS chats automatically, which has made RCS common on Android phones. Incoming RCS attachments are also downloaded in the background by default, so a file sent in a chat usually reaches the device before the user opens the conversation.

### 1.2 RCS file transfers

When RCS is used to transfer a file, the attachment itself is not included in the message. The sender client first uploads it to an RCS file service, then sends the recipient a GSMA FT-HTTP XML document containing the download URL and metadata. The recipient then fetches the file from that URL in a separate request, so a single transfer looks like the diagram below.

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/rcs-ft-http-flow.svg) The RCS message carries only metadata. Google Messages fetches the attachment from `<data url>` and saves it using `<file-name>`.

### 1.3 App-private storage

Like most Android applications, Google Messages keeps its data in an app-private directory, which Android’s application sandbox isolates from other apps. The figure below shows the parts of that directory that matter for this post.

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/google-messages-storage-layout.svg) Overview of the Google Messages app-private directories used by attachments, MDD, and SharedPreferences.

### 1.4 On-device spam and abuse classification

Google Messages uses on-device classifiers to check messages and phone numbers for spam and abuse. An internal framework called Moirai represents each classification task as a role with a name and a numeric ID. Initializing a role starts its classifier and requests the component files it needs.

One of these classification tasks is destination classification. When a message arrives from a sender treated as a non-contact, `OnDeviceStrangerDangerSpamProtection` passes the sender’s phone number to Moirai’s `classifyDestination()` API. Despite the API name, the “destination” here is the number of the incoming sender. In the analyzed build, this API selects the Moirai role `DESTINATION_CLASSIFICATION_ROLE_MDD`, identified by the numeric role ID `6103366989018783298`.

The `_MDD` suffix means that Mobile Data Download (MDD) supplies the role’s component files. MDD first reads a SharedPreferences record listing the role’s components and their types, then a second record mapping each component to its downloaded file in app-private storage. It returns the resolved component files and their metadata to Moirai, which passes each file and type to Tartarus, the native runtime that loads and executes classifier components. Tartarus selects a handler from the component type. The two types (ab)used in this post go to TinyScheme (type `1`) and TensorFlow Lite (type `2`). The resulting classification is returned to Google Messages. The diagram below shows this sequence as it normally runs.

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/google-messages-classification-flow.svg) From the sender number to the classification result: Moirai selects the role, MDD resolves its components from SharedPreferences and local files, and Tartarus runs the component types.

#### 1.4.1 MDD state and component resolution

[Mobile Data Download (MDD)](https://github.com/google/mobile-data-download) is a Google library included in Google Messages that downloads, updates, and locates the component files requested by Moirai roles. Because these files are managed separately from the APK, the programs and models used by on-device classifiers can be updated without a new Messages release. MDD organizes them into file groups, named collections of related files that it manages together, such as the component files required by a single classifier. It keeps its state in two SharedPreferences files: `gms_icing_mdd_groups.xml` describes the file groups and the components each group requires, while `gms_icing_mdd_shared_files.xml` tracks the local copies of those files and their state.

`gms_icing_mdd_groups.xml` and `gms_icing_mdd_shared_files.xml` are ordinary Android SharedPreferences: named key-value stores, each saved as an XML file in `shared_prefs/`. Google Messages updates their values through a `SharedPreferences.Editor`, and calling `apply()` or `commit()` makes Android write those values to the corresponding XML file.

That write replaces the existing file, so `SharedPreferencesImpl` protects it against interruption. It first renames the current `<name>.xml` to `<name>.xml.bak`, then writes the new `<name>.xml`, and deletes the backup once the write succeeds. Hence, the backup normally exists only while the XML file is being replaced. If it is still present the next time the preference is loaded, Android assumes the previous write was interrupted: it deletes the possibly incomplete `<name>.xml`, renames the backup to `<name>.xml`, and loads it.

Each MDD preference is read from disk the first time a process accesses it, then cached in memory for the rest of that process’s life. Android routinely terminates and recreates app processes, for example to reclaim memory, after a reboot, an app update or a crash, or when the user reopens an app after its process has been killed. A new Messages process therefore reads these preferences from disk again.

##### Component groups

MDD looks up a role’s group using two fields: `owner_package`, containing the Google Messages package name, and `group_name`, containing the role’s numeric Moirai ID. Each group entry in `gms_icing_mdd_groups.xml` contains one file entry for each required component, recording its ID, download URL, size, expected checksum, and `ProtectionComponentMetadata`, including the component type.

These records are stored as string entries, with both keys and values containing Base64-encoded protobufs. Once decoded, a group entry looks like this:

```
// Decoded group entry, simplified.
// Unrelated fields are omitted.
{
  "GroupKey": {
    "owner_package": "com.google.android.apps.messaging",
    "group_name": "<role ID>",
    "downloaded": true
  },
  "DataFileGroupInternal": {
    "group_name": "<role ID>",
    "file": [
      {
        "file_id": "<component ID>",
        "url_to_download": "<download URL>",
        "byte_size": "<size>",
        "checksum": "<checksum>",
        "custom_metadata": {
          "ProtectionComponentMetadata": {
            "component_type": 1 // Example integer component type
          }
        }
      }
      // ... one entry for each component
    ]
  }
}


```

A group record describes the components a classifier needs, but it does not say whether their files are already on the device or where they are stored. To find the local copy, MDD derives a file key from each component’s download URL, size, and checksum, then looks it up in `gms_icing_mdd_shared_files.xml`.

These keys and their associated values are also stored as Base64-encoded protobufs. Once decoded, the value is a `SharedFile` record containing the local filename and its download status:

```
// Decoded shared-file entry, simplified.
// Unrelated fields are omitted.
{
  "NewFileKey": {
    "url_to_download": "<download URL>",
    "byte_size": "<size>",
    "checksum": "<checksum>"
  },
  "SharedFile": {
    "file_name": "<local filename>",
    "file_status": "DOWNLOAD_COMPLETE"
  }
}


```

`DOWNLOAD_COMPLETE` tells MDD that the matching file is already available, so it resolves the stored `file_name` below `files/datadownload/shared/public/` in the [app-private directory](#app-private-storage) instead of downloading it again. MDD then returns the resulting file to Moirai, which passes it to Tartarus for processing.

#### 1.4.2 Component execution with Tartarus

Tartarus is the native runtime that loads protection components and executes the classifier logic they contain. It is implemented in `libtartarus_core.so`. For each resolved component file, Moirai passes Tartarus the file together with its `ProtectionComponentMetadata`, and Tartarus uses the first integer field of that metadata, the component type, to choose a handler. For the scope of this post, two component types are relevant.

##### Type 1: TinyScheme

Type `1` is Tartarus’ encoded-program format: an eight-byte envelope followed by an encoded [TinyScheme](https://tinyscheme.sourceforge.net/home.html) program. The envelope defines a 32-bit xorshift stream through three shift amounts, the order in which they are applied, and an initial state. For each encoded byte that follows, Tartarus advances the state and XORs the byte with the state’s low byte, then evaluates the decoded program with its embedded TinyScheme interpreter. The envelope is laid out as follows:

##### Type 2: TensorFlow Lite

Type `2` wraps a [TensorFlow Lite](https://ai.google.dev/edge/litert) model, which Tartarus passes to its native model-processing code. A TensorFlow Lite model is a graph of nodes, each specifying an operation and carrying the tensors and options that operation consumes. Besides the built-in operators, an application embedding TensorFlow Lite can register custom operators by name and supply their native implementations. Google Messages does this for `STRING_PROJECTION`, implemented in `libgoogle3.so`, which converts strings into fixed-width numeric representations using parameters stored in the model, including `num_bits` and `num_hash`. This is the operator later abused in [`T3`](#t3---corrupt-native-state).

A model can contain several nodes that invoke the same custom operator. In the analyzed build, initializing a `STRING_PROJECTION` node allocates a separate C++ object holding the configuration and working data that node needs while it runs. I refer to this per-node object as the operator state.

2 Exploit chain overview
------------------------

The attack hijacks the normal destination-classification flow described in [Section 1.4](#on-device-spam-and-abuse-classification) and unfolds in two phases. During preparation (`P`), an RCS filename path traversal plants the payloads and forged backups of the two MDD preferences. The next time Android recreates the Messages process, those backups replace the live state, making the destination classifier resolve the planted type-1 and type-2 components. During trigger and execution (`T`), an ordinary message from a non-contact sender initializes the classifier and sets the hijacked flow in motion. Tartarus first executes the attacker-controlled TinyScheme program, which prepares the process-dependent native stage, and then processes the malicious TensorFlow Lite model. `STRING_PROJECTION` corrupts native state and redirects control flow into loading the attacker’s native payload.

NOTE

Google Messages is processed with [R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization) before release, so many of its Java class and method names are obfuscated and change between builds. I use the original names where they survive in logging metadata, and descriptive aliases everywhere else.

P1 Plant files via an RCS filename path traversal
-------------------------------------------------

> **Disclosure note:** According to Google (see the screenshot in the [disclosure timeline](#disclosure-timeline)), this vector, meaning the path traversal itself and not its use in this exploit chain, was already known internally (“internally” meaning through an internal report, not a submission by an external researcher). As far as I know, the other vulnerabilities and the complete chain were not previously known.

The first vulnerability, which also serves as the entry point of the remote code execution (RCE) chain, is a path traversal in how Google Messages builds the local path for an incoming attachment. The receiver combines its own attachment directory, `files/rcs_attachments`, with the `<file-name>` from the sender’s XML, and interprets that untrusted value as a path rather than as a simple filename. A `<file-name>` starting with `../` therefore makes Google Messages create a new file outside the attachment directory, elsewhere in storage it can write to, filled with the attachment bytes supplied by the remote sender.

### P1.1 Root cause

When an FT-HTTP message arrives, Google Messages parses its XML into a `FileInfo` object. The parsing happens in `FileInfo.a()`, which reads the fields of the `<file-info>` element one by one. It performs some validation: for example, it rejects a file size that is not positive, an empty URL, or an empty content type. For `<file-name>`, the parser reads the element text into a local variable. The `FileInfo` constructor then copies that value into `mFileName`, the member field that stores the received filename. Neither operation removes its path syntax.

The relevant flow can be reduced to:

```
// Reconstructed and simplified from FileInfo

public final String mFileName;

public static FileInfo a(XmlPullParser parser) {
    String fileName = null;

    // The surrounding loop has positioned parser on a child of <file-info>.
    if ("file-name".equalsIgnoreCase(parser.getName())) {
        fileName = parser.nextText();
    }

    // Other parsed fields and validation omitted.
    return new FileInfo(type, fileName, size, url, /* ... */);
}

private FileInfo(Type type, String fileName, long size, String url, /* ... */) {
    this.mFileName = fileName;
    // Other assignments omitted.
}


```

`mFileName` eventually reaches `dpjw.l()`, together with `files/rcs_attachments` as the base directory.

```
// Reconstructed and simplified from dpjw.l(File, String, String).

private static synchronized File l(File base, String remoteName) {
    // Filename parsing is omitted.
    File destination = new File(base, remoteName);

    if (!destination.exists()) {
        destination.createNewFile();
        return destination;
    }

    // Existing-destination fallback omitted.
}


```

After building the destination, `l()` checks whether the file already exists. If it does not, `createNewFile()` creates it, provided that its parent directory already exists. If the file exists, `l()` generates a different name containing a random UUID. Google Messages then copies the downloaded attachment into the newly created file. The primitive can therefore create files with attacker-controlled contents, but cannot directly overwrite existing files or create missing parent directories.

`dpjw` also contains `m(base, candidate)`, identified in its logging metadata as `isSameOrSubDirectory`. This helper canonicalizes both paths and checks whether `candidate` remains inside `base`, but the vulnerable `l()` path does not call it before creating the file.

### P1.2 Files delivered by the PoC

My PoC delivers nine attachments. I intentionally keep each stage and its proof separate to make the chain easier to follow and verify. This number can be reduced substantially, as discussed in [Reducing the number of attachments](#reducing-the-number-of-attachments).

Two attachments are harmless text files sent with ordinary filenames and stored in `files/rcs_attachments/`. They start with known placeholder content and are later rewritten with evidence collected from inside the Google Messages process:

*   `scheme-proof.txt` records a unique marker, the current time, process status, and SELinux context when attacker-controlled TinyScheme code executes in [`T2`](#t2---execute-attacker-controlled-tinyscheme).
*   `native-proof.txt` records a separate marker, process identity, SELinux context, and memory mappings when attacker-controlled native code executes in [`T4`](#t4---load-and-execute-the-native-payload).

Five attachments use `../` filenames to escape `files/rcs_attachments/`, are stored in `files/`, and provide the payloads required by [`T2`](#t2---execute-attacker-controlled-tinyscheme) through [`T4`](#t4---load-and-execute-the-native-payload):

*   `scheme-stage.bin` contains the TinyScheme program that provides attacker-controlled code execution in [`T2`](#t2---execute-attacker-controlled-tinyscheme).
*   `model-template.bin` is the template from which [`T2`](#t2---execute-attacker-controlled-tinyscheme) prepares the malformed TensorFlow Lite model.
*   `runtime-model.bin` is the malformed TensorFlow Lite model patched in [`T2`](#t2---execute-attacker-controlled-tinyscheme) and processed in [`T3`](#t3---corrupt-native-state).
*   `coefficient-table.bin` contains the lookup table used in [`T2`](#t2---execute-attacker-controlled-tinyscheme) to adapt the model to the running process.
*   `native-payload.bin` contains the attacker-controlled native code executed in [`T4`](#t4---load-and-execute-the-native-payload).

The final two attachments use `../../shared_prefs/` filenames, are stored in `shared_prefs/`, and are used during [`P2`](#p2---replace-mdd-preferences-by-forging-their-backup-files):

*   `gms_icing_mdd_groups.xml.bak` replaces the component group selected by `DESTINATION_CLASSIFICATION_ROLE_MDD`, declaring two required components: a type-`1` TinyScheme program and a type-`2` TensorFlow Lite model.
*   `gms_icing_mdd_shared_files.xml.bak` maps those components to the local files `scheme-stage.bin` and `runtime-model.bin`.

#### P1.2.1 Reducing the number of attachments

A real attack could use fewer attachments. For example, the two proof files exist only to demonstrate the Scheme and native execution stages and can be removed. `coefficient-table.bin` can be embedded in `scheme-stage.bin`, while `runtime-model.bin` can serve as both the template and the file patched at runtime, removing `model-template.bin`.

P1 complete

P2 Replace MDD preferences by forging their backup files
--------------------------------------------------------

Now we need to make MDD recognize the files planted in [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal) as components of a Moirai classifier. This requires replacing its two preference files, but the path traversal primitive can only create files and both live `.xml` preferences already exist. For this reason, two of the files planted during that stage are forged backup copies of MDD’s preferences:

*   `shared_prefs/gms_icing_mdd_groups.xml.bak`
*   `shared_prefs/gms_icing_mdd_shared_files.xml.bak`

The next time Messages loads these preferences, the [backup recovery described in the background](#sharedpreferences) promotes the forged backups over the live MDD preferences.

### P2.1 Forging the MDD records

The two forged backups follow the formats described in [Component groups](#component-groups) and [Shared-file records](#shared-file-records). The forged group for role `6103366989018783298` lists two components whose sizes and checksums match files planted in [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal):

*   `scheme-stage.bin` is declared as type `1`, causing Tartarus to evaluate it as a TinyScheme program in [`T2`](#t2---execute-attacker-controlled-tinyscheme).
*   `runtime-model.bin` is declared as type `2`, causing Tartarus to process it as a TensorFlow Lite model in [`T3`](#t3---corrupt-native-state).

Each component is assigned a placeholder download URL. Together with its size and checksum, this URL identifies a forged shared-file record marked `DOWNLOAD_COMPLETE`. The only unusual values in these records are their local filenames:

```
// Decoded SharedFile values, one for each component.
// Keys derived from URL, size, and checksum are omitted.
[
  {
    "file_name": "../../../scheme-stage.bin",
    "file_status": "DOWNLOAD_COMPLETE"
  },
  {
    "file_name": "../../../runtime-model.bin",
    "file_status": "DOWNLOAD_COMPLETE"
  }
]


```

Both names escape MDD’s download directory and point to files planted in [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal). The next subsection explains how MDD resolves them.

#### P2.1.1 Second path traversal in MDD

The forged names are resolved through a second, independent path traversal, this time in MDD’s local-name resolver. MDD first turns the stored `file_name` into a URI below its download directory:

```
// Reconstructed and simplified from DirectoryUtil.getOnDeviceUri(...)
Uri base = getDownloadDirectory(context, account);

return base.buildUpon()
        .appendPath(storageClass)
        .appendPath(sharedFile.getFileName())
        .build();


```

`appendPath()` percent-encodes the slashes in `../../../scheme-stage.bin`, so the complete name initially remains a single URI segment. MDD’s local-storage adapter then converts that URI into a filesystem `File`:

```
// Reconstructed and simplified from AndroidUriAdapter.toFile(...)
List<String> segments = uri.getPathSegments();
String childPath = TextUtils.join(
        File.separator,
        segments.subList(1, segments.size()));

return new File(context.getFilesDir(), childPath);


```

This conversion reverses the encoding. `getPathSegments()` returns decoded segments, so the final segment becomes `../../../scheme-stage.bin` again. Joining the segments with `File.separator` turns its slashes back into path separators. The result is passed directly to `new File()` without canonicalization or any check that it remains inside the MDD download directory.

The three `..` components escape `public/`, `shared/`, and `datadownload/`, reaching the `files/` directory where [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal) placed the payloads:

```
/data/user/0/com.google.android.apps.messaging/files/
    datadownload/shared/public/../../../scheme-stage.bin
=> /data/user/0/com.google.android.apps.messaging/files/scheme-stage.bin

/data/user/0/com.google.android.apps.messaging/files/
    datadownload/shared/public/../../../runtime-model.bin
=> /data/user/0/com.google.android.apps.messaging/files/runtime-model.bin


```

NOTE

An interesting potential variant of the PoC would not need this second path traversal. If `files/datadownload/shared/public/` already exists, [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal) could place the payloads there directly, for example by setting `<file-name>` to `../datadownload/shared/public/scheme-stage.bin`. Before the forged preferences are promoted, however, MDD may treat those files as unaccounted for and delete them during its `MDD.MAINTENANCE.PERIODIC.GCM.TASK` cleanup. Since this second traversal was available and easy to use, I preferred to place the payloads directly under the application’s `files/` directory, which is guaranteed to exist by the time [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal) processes an attachment and lies outside that cleanup.

Preparation complete

T1 Trigger destination classification
-------------------------------------

After [`P2`](#p2---replace-mdd-preferences-by-forging-their-backup-files), the planted state is ready but dormant. Activating it takes only one ordinary `text/plain` RCS message from a number treated as a non-contact. The message needs no attachment or malformed content, its text is irrelevant, and so is the classification verdict. Its arrival starts the [destination-classification flow described in Section 1.4](#on-device-spam-and-abuse-classification).

This time, however, the flow uses the state forged in [`P2`](#p2---replace-mdd-preferences-by-forging-their-backup-files). MDD therefore resolves the classifier’s components to the planted `scheme-stage.bin` and `runtime-model.bin`, as type `1` and type `2`. Tartarus begins with the type-1 component, leading into [`T2`](#t2---execute-attacker-controlled-tinyscheme).

T1 complete

T2 Execute attacker-controlled TinyScheme
-----------------------------------------

Because [`P2`](#p2---replace-mdd-preferences-by-forging-their-backup-files) marks `scheme-stage.bin` as type `1`, Tartarus processes it using the [type-1 format](#component-types-and-tartarus) described in the background. My PoC uses shifts `13`, `17`, and `5`, the initial state `0x6d2b79f5`, and order selector `0`, which applies the first left shift, then the right shift, and finally the second left shift:

```
state ^= state << 13
state ^= state >>> 17
state ^= state << 5

decoded_byte = encoded_byte ^ low_byte(state)


```

Since XOR is its own inverse, the same operation can be used to encode the program. The PoC applies this byte stream to the plaintext Scheme source, prefixes the eight-byte envelope, and stores the result as `scheme-stage.bin`.

Tartarus decodes the file and evaluates the program with its embedded TinyScheme interpreter while constructing the classifier. At this point, attacker-controlled Scheme code is running inside the Google Messages process with the capabilities exposed by the interpreter.

The program first overwrites `scheme-proof.txt` with information about the running process. This confirms TinyScheme execution even if the later native stage crashes. It then continues by preparing the native stage.

### T2.1 Preparing the native stage

The native execution stage uses the malformed TensorFlow Lite model in `runtime-model.bin`. When Tartarus processes it in [`T3`](#t3---corrupt-native-state), one of its operators writes past the end of its output buffer and corrupts a nearby C++ object. When the operator loop finishes, its normal epilogue makes an indirect call through the corrupted object’s vtable. This redirects control flow through existing code in `libgoogle3.so` to a wrapper around `dlopen()`, which loads the AArch64 ELF stored in `native-payload.bin` during [`T4`](#t4---load-and-execute-the-native-payload).

This requires three conditions tied to the running process, which I prepare using the TinyScheme code execution obtained above:

*   **Making the native payload available.** With Scheme, I open `native-payload.bin`, keep it open, and identify its file descriptor. As long as that descriptor remains open, `/proc/self/fd/<n>` provides a valid pathname to the ELF for the later `dlopen()` call.
    
*   **Resolving ASLR-dependent addresses.** I read `/proc/self/maps` to find the current base of `libgoogle3.so` and derive the required vtable and loader-wrapper addresses. I encode the vtable address into `runtime-model.bin`.
    
*   **Grooming the Scudo heap.** From Scheme, I perform heap grooming against the relevant Scudo size class. I allocate equal-sized strings, keep selected strings alive with the NUL-terminated `/proc/self/fd/<n>` pathname and loader-wrapper address, and release selected neighbors through the garbage collector. The resulting free slots bias later allocations toward the layout required in [`T3`](#t3---corrupt-native-state).
    

T2 complete

T3 Corrupt native state
-----------------------

The `STRING_PROJECTION` custom operator, described under [Type 2: TensorFlow Lite in Section 1.4.2](#native-model-execution), uses `num_bits` and `num_hash` inconsistently. While preparing the model, it computes the output width as `num_bits * num_hash` using 32-bit arithmetic without checking for overflow. The wrapped result determines the size of the `UINT8` output tensor. When TensorFlow Lite later runs the operator, its projection loops still use the original parameter values, and each byte is written without checking its index against the actual tensor size:

```
// Reconstructed and simplified.
// The production implementation uses nested loops.
uint32_t output_width =
        (uint32_t) num_bits * (uint32_t) num_hash;  // may wrap

uint8_t *output = allocate_uint8_tensor(output_width);

for (int32_t bit = 0; bit < num_bits; bit++) {
    int32_t index = /* next projection output index */;
    output[index] = projected_byte;  // no check against output_width
}


```

My `runtime-model.bin` invokes `STRING_PROJECTION` with:

```
num_bits = 0x40000018
num_hash = 4


```

Their product does not fit in 32 bits:

```
0x40000018 * 4 = 0x100000060
low 32 bits    = 0x00000060 = 96


```

Since each `UINT8` element occupies one byte, the wrapped width produces a 96-byte tensor while the loops continue using `num_bits = 0x40000018`. The result is a forward out-of-bounds write of model-controlled bytes into the heap memory following the output.

### T3.1 Corrupting the operator state

The target of the out-of-bounds write is the [`STRING_PROJECTION` operator state](#native-model-execution). Its first machine word is a vtable pointer. When code calls one of the object’s virtual methods, it reads this pointer, selects an entry from the referenced table, and jumps to the native function stored there. For example, after the projection loops finish, the normal epilogue reads entry `[4]` and calls the function it contains.

The object also contains fields at `+0x28` and `+0x2c` that control whether the projection loops continue. During the overflow, the POC overwrites both parts of the object. Replacing the vtable pointer redirects the epilogue call, while clearing the loop-control fields stops the oversized loops. This allows the operator to reach the epilogue before the out-of-bounds write reaches inaccessible memory and crashes the process.

For the overflow to reach these fields, the state object must be placed shortly after the output buffer. This depends on Scudo, Android’s native heap allocator. Scudo groups similar allocation sizes into size classes and keeps recently freed chunks in a cache used by the current worker thread, allowing later allocations of the same size to reuse them.

The target operator-state object is a 160-byte allocation, which Scudo serves from its `0xb0` size class once metadata and alignment are included. The parameters above make TensorFlow Lite prepare a 96-byte output. In the measured layout, that output sits inside a larger 160-byte allocation, so it falls into the same `0xb0` class as the target object. A 151-byte Scheme string lands there as well, allowing TinyScheme to groom the cache that later serves both native allocations.

The [`T2` grooming](#preparing-the-native-stage) allocates 1,024 such strings, uses their addresses to find consecutive blocks, frees selected neighboring pairs through the garbage collector, and keeps the surrounding strings alive. When Tartarus initializes the type-2 component on the same worker thread, the useful layout places the allocation containing the output immediately before the target object.

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/state-placement-layout.svg) The vulnerable output and the operator-state object occupy adjacent `0xb0`-byte Scudo heap blocks.

T3 complete

T4 Load and execute the native payload
--------------------------------------

Once the cleared loop-control fields stop the projection loops, `STRING_PROJECTION` reaches its normal epilogue and makes its usual virtual call through entry `[4]` of the object’s vtable. During the out-of-bounds write, I replace the object’s original vtable pointer with the relocated address of another vtable already present in `libgoogle3.so`. Entry `[4]` of that table leads to an existing virtual-function gadget in `libgoogle3.so`, at `+0xfaaebc` in the tested build: a short function whose purpose here is to make a second indirect call.

A virtual call passes the object it operates on as the implicit first argument, `this`, which on AArch64 travels in register `x0`. When the gadget starts, `x0` therefore points to the base of the corrupted operator-state object. The gadget first loads the target of the second indirect call from `x0 + 0x188`, while `x0` still points to the object. It then adds `0x170` to `x0`, which becomes the first argument passed to the loaded target, and tail-calls it:

```
// Reconstructed and simplified: gadget reached through entry [4].
void gadget(void *object) {                           // x0 = object
    void (*next)(const char *) =
        *(void (**)(const char *))(object + 0x188);

    next(object + 0x170);                             // x0 = object + 0x170
}


```

Controlling the bytes at `object + 0x170` and `object + 0x188`, where `object` is the base address of the corrupted operator-state object, therefore gives me control of both the next function and its first argument. Those bytes come from the Scheme strings retained in [`T2`](#t2---execute-attacker-controlled-tinyscheme). In the successful heap arrangement, one retained string begins at `object + 0x160`. Scheme writes the NUL-terminated pathname `/proc/self/fd/<n>` at offset `+0x10` within that string and the address of a wrapper around `dlopen()` at offset `+0x28`. Relative to the object, these values appear exactly at `+0x170` and `+0x188`.

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/t4-control-flow.svg) From the corrupted vtable to the attacker-supplied native payload.

The gadget therefore jumps into the selected wrapper, which receives the pathname in `x0`, sets `x1` to `RTLD_LAZY`, and transfers control to `dlopen()`, effectively calling:

```
dlopen(pathname, RTLD_LAZY);


```

`/proc/self/fd/<n>` resolves to `native-payload.bin`, which Scheme opened and kept open during [`T2`](#t2---execute-attacker-controlled-tinyscheme), so `dlopen()` loads the attacker-supplied ELF.

### T4.1 The native payload

`native-payload.bin` is an attacker-supplied AArch64 `ET_DYN` ELF with a crafted `.init_array`, which makes Android’s dynamic linker run the attacker’s native code while loading the file. That code runs before `dlopen()` returns, on the same thread and inside the Google Messages process, turning the control-flow hijack into arbitrary native code execution.

Like the Scheme stage, the native payload I used for the PoC records its execution by overwriting a file delivered during [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal), this time `native-proof.txt`. It uses direct system calls (i.e., without relying on Java or Scheme) to write a marker, followed by the contents of `/proc/self/status`, `/proc/self/cmdline`, `/proc/self/attr/current`, `/proc/uptime`, and `/proc/self/maps`, which describe the process in which it is running.

3 Reliability and retries
-------------------------

The native stage depends on Scudo grooming, so it does not succeed every time, but the persistent preparation compensates for that. The payload files planted in [`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal) and the forged MDD state from [`P2`](#p2---replace-mdd-preferences-by-forging-their-backup-files) survive a Messages crash. Once Android recreates the process, the attacker only needs to send another ordinary message through the same non-contact classification path. This initializes the Tartarus-backed classifier again, which reloads the planted components and starts another native-execution attempt without redelivering any attachments. In this sense, the planted state works like a backdoor. Removing it requires clearing Google Messages’ application data. The files belong to the Messages UID and reside in its private data directory, so on a normal non-rooted device even ADB shell cannot delete them individually.

4 Bonus: Sending the traversal filename
---------------------------------------

Before creating the outgoing FT-HTTP metadata, the normal compose flow in Google Messages keeps only the last component of the attachment’s filename. This means the `../` components never leave the sender, so the bug cannot be reproduced by simply attaching a file. I needed another way to send the attachment with its filename intact.

### 4.1 Sending directly through Google’s RCS services

The idea is to manually reproduce what Google Messages does when sending an RCS attachment. Using a legitimate RCS identity, I upload the file and send the message directly through the same Google RCS services used by the app, without passing the attachment through Google Messages’ compose pipeline. This lets me construct the FT-HTTP XML myself.

Sending the message manually requires the configuration and credentials of an active RCS SIM. Over ADB, the diagnostic output of `BugleContentProviderInternal` shows the active configuration for each SIM, including the upload endpoint (`mFtHttpContentServerUri`) and messaging endpoint (`tachyonUrl`). The short-lived authentication token is stored separately in the Messages database.

The database lives in Google Messages’ private app data, so on a non-rooted device it cannot be pulled directly over ADB. The app can, however, export a copy itself. Entering `*xyzzy*`, including the asterisks, in the app’s search bar enables the hidden Debug menu, as described in [Google’s RCS debugging guide](https://developers.google.com/business-communications/rcs-business-messaging/support/overview/capture-bug-report). Selecting `Debug -> App commands -> Dump Database` then creates the export and opens Android’s share sheet.

To make my life easier, I automated the whole process as part of the PoC using a small companion app installed on the sender and a Python script running on the Linux computer connected to it over ADB.

5 Test environment
------------------

I developed and tested the complete chain on the following device and Google Messages build. All reconstructed and simplified code snippets in this post come from the same build.

```
Device:           Pixel 9 Pro XL (komodo)
Android:          17
Security patch:   2026-08-05
Fingerprint:      google/komodo/komodo:17/CP2A.260805.005/15828068:user/release-keys
Google Messages:  messages.android_20260827_01_RC02.phone_dynamic
Version code:     322065063


```

I also statically confirmed the receiver-side path traversal ([`P1`](#p1---plant-files-via-an-rcs-filename-path-traversal)) in the Wear OS build `messages.android_20260803_03_RC01.wear_dynamic` (`319226500`). I did not develop or test the rest of the chain on Wear OS.

6 PoC code
----------

I decided to keep the PoC code private for now. I intend to publish it in my [CVE-Reports](https://github.com/io-no/CVE-Reports) repository in the coming weeks and add a direct link here. Until then, I can share it upon a motivated request. If interested, email me at [io.no.ctf@gmail.com](mailto:io.no.ctf@gmail.com) with a brief explanation of who you are and what you intend to use it for.

7 Changes after disclosure
--------------------------

Around the time of publishing this post, I inspected more recent Google Messages versions and identified the patches affecting the chain. For traceability, and to help understand which versions contained each piece of the chain, I followed up with the Google Security Team asking which version introduced each change, but I did not receive a reply on this matter. Google publishes many release candidates and rolls them out progressively, so a device does not necessarily receive each one. Between `322065063` (excluded) and `329290063` (included), there are 47 distinct, publicly archived standard `phone_dynamic` version codes, excluding betas and architecture- or screen-specific variants. I therefore analyzed all of them manually. By “manually”, I mean that I manually wrote a prompt to my cousin Codex asking it to enumerate, download, verify and compare all of them. Hence, the patch-introduction timeline below is a best-effort, LLM-powered reconstruction based on public builds.

Some links in the chain are actual vulnerabilities, such as the two path traversals and the `STRING_PROJECTION` memory corruption, so I looked for concrete fixes. The others are legitimate behavior that the exploit can abuse only after earlier vulnerabilities give it the necessary capabilities, so it is expected that they stay unchanged, or that only their current behavior is adjusted to make them harder to use in similar exploit chains.

The Google Security Team also told me that it took remediation action based on the TinyScheme part of the chain, and that TinyScheme was removed as a result of this report.

8 Disclosure Timeline
---------------------

I shared this post with Google before publication. I also asked which CVEs would cover the different vulnerabilities in the chain, but I have not received a reply. I will update this post if I receive any news.

1.  2 September 2026: Reported through the Google Mobile Vulnerability Reward Program.
2.  8 September 2026: Submitted an addendum extending the chain to native code execution by loading an attacker-controlled AArch64 ELF (the initial report stopped at attacker-controlled TinyScheme execution).
3.  23 September 2026: Google accepted the report and filed a bug with the product team.
4.  19 November 2026: A $5,000.00 novelty bonus was awarded.

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/reward-response.png)

![](https://towerofhanoi.it/writeup_files/google-messages-rcs-rce/mobile-vrp-reward-table.png)