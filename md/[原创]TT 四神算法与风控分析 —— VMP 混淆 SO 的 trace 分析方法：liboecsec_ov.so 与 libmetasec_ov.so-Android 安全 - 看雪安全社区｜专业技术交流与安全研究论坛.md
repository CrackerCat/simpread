> 本文由 [简悦 SimpRead](http://ksria.com/simpread/) 转码， 原文地址 [bbs.kanxue.com](https://bbs.kanxue.com/thread-293769.htm#msg_header_h2_4)

> 看雪安全社区是一个非营利性质的技术交流平台，致力于汇聚全球的安全研究者和开发者，专注于软件与系统安全、逆向工程、漏洞研究等领域的深度技术讨论与合作。

> **摘要**：分析 stripped 的 ARM64 混淆风控 SO 时，直接对着静态反汇编硬翻往往事倍功半：控制流平坦化、偏移内联 `SVC #0`、自发信号跳转和自定义 VMP 会把单次逻辑拉长到几十万条指令。本文以 `liboecsec_ov.so` 与 `libmetasec_ov.so` 为例，完整记录用 `runidbg 0.6.0`（真机 Unicorn/QBDI 双后端与入口过滤采集 + 离线 `triage`/`crypto-scan`/`calltree`/`regs`/`taint`/`vm`/`decompile`/`batch-diff`）配合 AI（Gemini Neon High，Ultra x20）做动态轨迹分析的排查过程：怎么挑入口过滤噪音、怎么切窗拆反调试、怎么先用污点切片穿透 VMP 再按需做结构提升，以及怎么靠多样本差分纠正单次轨迹里的误判。两份样本的协议和签名还原结果放在对应环节作验真，文末整理出四套可直接复用的通用分析流程。

**工具地址**：[https://github.com/tiwe0/runidbg](https://bbs.kanxue.com/elink@6f1K9s2c8@1M7s2y4Q4x3@1q4Q4x3V1k6Q4x3V1k6Y4K9i4c8Z5N6h3u0Q4x3X3g2U0L8$3#2Q4x3V1k6@1K9i4N6W2x3q4)9J5c8Y4u0#2L8X3W2V1j5X3M7%60.)（纯 Rust Android ARM64 仿真器、离线 `.rtrace` 分析引擎与真机 Trace 工具链）

**声明**：本文仅讨论二进制分析思路、离线 Trace 技术与真机插桩实现，不涉及任何风控绕过、协议伪造或自动化攻击代码。

样本一 **`liboecsec_ov.so`** 为环境风控库，样本二 **`libmetasec_ov.so`** 为签名库，两者均在一定程度使用了 VMP 进行保护。

本文选取某海外客户端中并存的两套 stripped ARM64 风控签名库 **`liboecsec_ov.so`** 与 **`libmetasec_ov.so`** 作为并列分析对象。两者体积都在 1.4~2.1 MB 之间，均开启 `BIND_NOW`、带超过百项 `.init_array` 构造器，并在核心路径上部署了自定义 32×64-bit 寄存器虚拟机、内联 `SVC #0` 系统调用与魔改密码学组件；但它们在入口形态、对抗手段和加密流水线上各有侧重，合在一起正好覆盖了移动风控 SO 最常见的两类实战结构：

*   **`liboecsec_ov.so`**（1.45 MB，Build-ID `7773f6e1…`）：直接链接 `libsscronet.so`，通过 `RegisterNatives` 暴露多组 JNI 入口，并将原生回调 `+0xde358` 注册给网络栈底层。分析阻力主要在**反分析与单点 VMP**：偏移内联 `SVC #0` 叠加 11 条指令自校验、`SIGRTMAX (64)` 自发信号与 `siglongjmp` 状态字校验、双进程 `ptrace` 硬件断点探测、41 KiB 两级加密跳转表 VMP，以及 333 处 `0xdeadbeef` 家族字符串解密桩。
*   **`libmetasec_ov.so`**（2.08 MB，Build-ID `51c401d0…`，`sha256: ef69ccf6…`）：不直接依赖 Cronet，而是把初始化、端侧采集与四头出签（`X-Gorgon` / `X-Khronos` / `X-Argus` / `X-Ladon`）全部收口到单个 JNI 命令分发入口 `+0x120be0`（按 `W2` 传入 `cmd_id` 路由）。分析阻力主要在**入口降噪、分布式 VM 与混合密码学**：单次四头轨迹长达 424 万条指令，混合了缺回写变体 RC4、Simon-128 PRNG、SM3、AES-256-CBC、148 处分布式 `br X15` 派发点承载的 Speck-128 / ARX72，以及多个时间派生黑盒字段。

<table><thead><tr><th>对比维度</th><th>样本一：<code>liboecsec_ov.so</code></th><th>样本二：<code>libmetasec_ov.so</code></th></tr></thead><tbody><tr><td>ELF 静态轮廓</td><td>1,450,920 B，AArch64 <code>stripped</code>，<code>BIND_NOW</code>，<code>.init_array</code> 172 项</td><td>2,082,448 B，AArch64 <code>stripped</code>，<code>BIND_NOW</code>，<code>.init_array</code> 148 项</td></tr><tr><td>外部依赖与入口形态</td><td>链接 <code>libsscronet.so</code>；多 JNI 入口 + Cronet 原生回调 <code>+0xde358</code></td><td>链接 <code>libnpth_dl.so</code>；单 JNI 入口 <code>+0x120be0</code> 按 <code>cmd_id</code> 分发</td></tr><tr><td>负责的签名头</td><td><code>O-BRUC-NTID</code>（主验证）及 <code>OEC-CS-EGL</code> / <code>X-TTS-CSID</code> / KMS 通道</td><td><code>X-Gorgon</code> / <code>X-Khronos</code> / <code>X-Argus</code> / <code>X-Ladon</code> 四头并签</td></tr><tr><td>核心反分析手段</td><td>不透明谓词、偏移 <code>SVC</code> + 11 指令自校验、<code>SIGRTMAX</code>、<code>ptrace</code> 观察点</td><td>189 处内联 <code>SVC #0</code>、高频初始化噪音、0 条原生 <code>ROR/EXTR</code></td></tr><tr><td>自定义 VMP 架构</td><td>41 KiB 解释器 <code>+0x75a60</code>，<code>X19</code> 32 寄存器堆，两级加密跳转表</td><td>分布式解释器 <code>+0x53fec</code> 等 148 处 <code>br X15</code>，<code>X25</code> 32 寄存器堆</td></tr><tr><td>密码学与编码栈</td><td>SHA-256、标准 RC4、IEEE CRC32、随机置乱、3 套运行期串解密</td><td>MD5、缺回写变体 RC4、Simon-128、SM3、Speck-128、ARX72、AES-256-CBC</td></tr><tr><td>真机采集策略</td><td><code>JNI_OnLoad</code> 走 Unicorn，高频业务回调走 QBDI</td><td><code>filter</code> + <code>unique_reg</code> + <code>probe</code> 热切换筛除高频 <code>cmd_id</code></td></tr><tr><td>离线分析侧重点</td><td><code>vm --layout</code> 提升 + <code>decompile --verify-trace</code> + <code>.rodata</code> 反扫</td><td><code>crypto-scan</code> 切四头 + <code>vm --merge-by-bcmem</code> 单轮穿透 + <code>batch-diff</code> 288B</td></tr></tbody></table>

下面两章按完全一致的六步主线（模块装配与采集 → 宏观分诊与区间定位 → 前置对抗或底座拆解 → 定制 VMP 深度剖析 → 协议差分与离线验真 → 由动及静反推全库轮廓），依次记录两份样本的完整排查过程：

![](https://bbs.kanxue.com/upload/attach/202612/939147_9Q9HAZG8D5NNXGQ.png)  
_图 1：五阶段 runidbg 0.6.0 动态分析主线总览_

先看 `liboecsec_ov.so`（`sdk_version=3.2.4.i18n`）的静态轮廓：

*   **基础属性**：1,450,920 字节，AArch64 ELF64，`stripped`，开启 `BIND_NOW`，GNU Build-ID 为 `7773f6e1b749decc141fb3a4264f725040115595`。
*   **编译环境（`.comment`）**：由 Android NDK r25c（Clang 14.0.7 + LLD 14.0.7）与一套基于 LLVM 9.0.0 定制的混淆编译器混合编译。
*   **动态依赖（`DT_NEEDED`）**：`liblog.so`、`libsscronet.so`、`libm.so`、`libc++_shared.so`、`libdl.so`、`libc.so`。直接导入了 7 个 `Cronet_Engine_*` 符号（包括 `Cronet_Engine_SetOecOpaque`），说明请求签名直接插在网络库原生层。
*   **导出表与静态自注册机制**：静态导出表只有 3 个符号，分别是 `JNI_OnLoad`（`+0x85f40`）和两个弱符号构造器，反修饰后为：
    
    ```
    oecsec::GECCS0_SubstringManager2::GECCS0_SubstringManager2();
    oecsec::GECCS0_SubstringManager2::cs_indexOf::cs_indexOf(
        oecsec::CSModuleID, oecsec::CSModuleBase* (*)());
    
    
    ```
    
    配合长达 1,376 字节、包含 **172 个静态构造器**的 `.init_array`（`+0x15b4d0`），整个库采用 C++ 静态对象自注册工厂模式：SO 加载阶段就将各业务子模块的 `(CSModuleID, factory_fn)` 写入全局注册表，后续 Java 层通过统一的 `CS.a(cmd_id, ...)` 查表路由，不暴露分散的导出函数。

#### `liboecsec_ov.so` 整体结构

![](https://bbs.kanxue.com/upload/attach/202612/939147_DPYCQAUGBCM8F37.png)  
_图 2：liboecsec_ov.so 整体模块与签名架构_

#### 入口定位与双后端配置

因为这个库强绑定了 `libsscronet.so` 的运行时对象，又带有信号跳转和内联系统调用自校验，直接用 `runidbg-zygisk` 在真机 App 进程里按入口录制全量轨迹更省前期补桩成本。通过 `JNI_OnLoad` 的两次 `RegisterNatives` 与 `.rela.dyn` 重定位表，确定 4 个关键入口：

*   **`JNI_OnLoad`（`+0x85f40`）**：注册 `CSManagerUtils` 与 `CS`，执行反调试与环境自检；一次性冷启动路径选 **Unicorn** 省去 LLVM JIT 冷编译时间，借助可执行 ARM64 返回哨兵兼容 `SIGRTMAX + siglongjmp` 非局部返回；
*   **`+0x8653c`**（`setLiteTokenInfoNative`）、**`+0x106d34`**（`CS.a` 统一命令分发口）、**`+0xde358`**（Cronet 原生回调指针，读 `+0x1707a8` AB 开关后尾跳 `+0xddedc` 或 `+0xd5b40`）：高频业务路径走 **QBDI**，热调用速度快，且启动时读取 `getauxval` 的 `HWCAP_PACA`/`HWCAP2_BTI` 适配芯片特性，避免无 PAC 机型触发 `SIGILL`。两者都不改动 `.text` 机器码，内联 `SVC` 自校验可自然通过。

```
{
  "package_name": "com.example.target",
  "backend": "qbdi",
  "target_libs": ["liboecsec_ov.so"],
  "auto_include_app_deps": false,
  "hooks": [
    { "lib": "liboecsec_ov.so", "symbol": "JNI_OnLoad", "backend": "unicorn" },
    { "lib": "liboecsec_ov.so", "offset": "0x106d34", "backend": "qbdi" },
    { "lib": "liboecsec_ov.so", "offset": "0xde358", "backend": "qbdi" },
    { "lib": "liboecsec_ov.so", "offset": "0x8653c", "backend": "qbdi" }
  ],
  "trace_level": "full",
  "max_insns": 2500000,
  "max_hits": 80,
  "error_fallback": "native",
  "shadow_return": false,
  "stealth": true
}


```

冷启动 App 进入首页后进程无闪退，共落盘 12 份全量 `.rtrace`（含指令流、寄存器增量、内存读写及 HLE 事件）。`+0xde358` 在两个独立线程（`tid11760` 与 `tid12619`）上各录下一次完整的线上 `/vc/setting` 请求签名，可直接做双样本差分验证。

拿到多份 `.rtrace` 后，在 `runidbg 0.6.0` 里不需要手写循环脚本，直接一条 `runidbg-cli triage <dir>` 就能批量扫出每份轨迹的指令数、内联 `SVC` 次数与全部命中密码学窗口（包括短窗口 4B 查表 `CRC32 (Table)`）：

```
$ runidbg-cli triage ./zygisk_traces_b/

  FILE                           INSNS     PCs     EXT  SVC  CRYPTO / NOTE
  0xde358_hit5_tid14743.rtrace  286765    9745  125326    0  crypto=[CRC32 (Table)(x16), CRC32 (Table)(x7), CRC32 (Table)(x8), CRC32 (Table)(x86), RC4 (256B-State)(x677), SHA-256(x32), SHA-256(x34)]
  0xde358_hit1_tid14743.rtrace  276706   10196  119797    0  crypto=[CRC32 (Table)(x7), CRC32 (Table)(x8), CRC32 (Table)(x86), RC4 (256B-State)(x678), SHA-256(x32), SHA-256(x34)]
  0x8653c_hit1_tid14453.rtrace    9528    1246    3933    0  crypto=[RC4 (256B-State)(x710)]
  0x106d34_hit3_tid14446.rtrace   2313    1098    1370    0
  0x106d34_hit1_tid14446.rtrace    404     294     261    0
  0x8652c_hit1_tid14453.rtrace       8       8       9    0


```

先看首轮冷启动 12 份轨迹的整体轮廓：

<table><thead><tr><th>轨迹入口</th><th>对应接口</th><th>后端</th><th>指令数</th><th>主要外部调用 / 密码学特征</th></tr></thead><tbody><tr><td><code>JNI_OnLoad</code> (<code>+0x85f40</code>)</td><td>初始化与注册</td><td>Unicorn</td><td>3,706</td><td><code>RegisterNatives ×2</code>、7 次内联 <code>SVC #0</code>、<code>sigaction</code> / <code>sigprocmask</code></td></tr><tr><td><code>+0x8653c</code> (<code>hit1</code>)</td><td><code>setLiteTokenInfoNative</code></td><td>QBDI</td><td>9,528</td><td><code>RC4 (256B-State)</code> <code>[#2605..#7933]</code> (<code>+0x11b690</code>)</td></tr><tr><td><code>+0x106d34</code> (<code>hit1</code>)</td><td><code>CS.a(0x01000003, ...)</code></td><td>QBDI</td><td>404</td><td><code>FindClass</code>、<code>GetObjectRefType</code>、<code>NewGlobalRef</code>（缓存 Java 上下文）</td></tr><tr><td><code>+0x106d34</code> (<code>hit2</code>)</td><td><code>CS.a(0x01000004, ...)</code></td><td>QBDI</td><td>681</td><td><code>FindClass</code>、<code>pthread_once</code> / <code>pthread_setspecific</code>（初始化 TLS）</td></tr><tr><td><code>+0x106d34</code> (<code>hit3</code>)</td><td><code>CS.a(0x04000001, ...)</code></td><td>QBDI</td><td>2,313</td><td><code>getBytes("utf-8")</code> 解析 JSON 开关（<code>enable_comp_pa</code>/<code>enable_csid</code>），返回 <code>Boolean</code></td></tr><tr><td><code>+0xde358</code> (<code>tid11760</code> / <code>tid12619</code>)</td><td>Cronet 原生回调 (<code>lite_sign</code>)</td><td>QBDI</td><td>233,467 / 209,875</td><td><code>SHA-256 ×2</code> (<code>+0x11b92c</code>)、<code>RC4</code> (<code>+0x11bb14</code>)、<code>CRC32</code> (<code>+0xfb8a8</code>)、VMP ×3</td></tr></tbody></table>

`crypto-scan` 直接给出了加密算法的精确起止序号与读写地址：

```
$ runidbg-cli crypto-scan 0x8653c_hit1.rtrace

  RC4 (256B-State) [#0002605..#0007933] pc=+0x11b690 hits=710 | in=[0x7a64f15c40[16B], 0x7a64f2c800[16B]] out=[0x7a64f20170[16B]]

$ runidbg-cli crypto-scan 0xde358_hit1_tid11760.rtrace

  SHA-256          [#0153677..#0158147] pc=+0x11b92c hits=34  consts=[0x3c6ef372, 0x428a2f98, 0x6a09e667, ...]
  RC4 (256B-State) [#0189997..#0200482] pc=+0x11bb14 hits=692 consts=[0x000000cc, 0x000000ff]
  SHA-256          [#0190397..#0193731] pc=+0x11b92c hits=32  consts=[0x3c6ef372, 0x428a2f98, 0x6a09e667, ...]
  CRC32            [#0206129..#0206339] pc=+0xfb8a8  hits=4   consts=[0xedb88320]


```

再配合 `runidbg-cli calltree --min-insns 200`，可以看到 `+0xde358` 前 14.9 万条指令都在做请求头解析与键名大写归一化（`accept-encoding`、`sdk-version`、`user-agent`、`rpc-persist-pyxis-policy-v-tnc` 等），核心签名函数 `+0xfdda8` 在两份轨迹里执行指令数完全一致（均为 **61,396 条**），其中 `+0xfb8c0` 占 54,514 条：

```
[#0149517..#0210912] 61,396 insns  +0xfdda8  (lite_sign 外层包装)
  [#0152377..#0206890] 54,514 insns  +0xfb8c0  (lite_sign 核心逻辑)
    [#0153618..#0167644] 14,027 insns  +0x100628  SHA-256 #1 (226B 输入 -> 32B 摘要)
    [#0168148..#0176725]  8,578 insns  +0xfda68   定制 VMP #1 (块 0, 8B)
    [#0176726..#0177622]    897 insns  +0xfc550   原生变换 (块 1, 8B)
    [#0177623..#0183127]  5,505 insns  +0xfdb60   定制 VMP #2 (块 2, 8B)
    [#0183509..#0187620]  4,112 insns  +0xfdae4   定制 VMP #3 (块 3, 8B)
    [#0189909..#0193919]  4,011 insns  +0x100628  SHA-256 #2 (8B 种子 -> 32B 派生密钥)
    [#0194058..#0200524]  6,467 insns  +0x1006ac  RC4 加密 (64B 内层明文)
    [#0205927..#0206540]    614 insns  +0xfb874   IEEE CRC32 (86B 信封校验)
  [#0207902..#0208940]  1,039 insns  +0xed0b4  Base64 编码 (90B -> 120 字符)


```

顺着 `JNI_OnLoad` 的 3,706 条轨迹指令，结合静态反汇编，可以把样本里布设的五类对抗手段逐一拆清楚：

#### 1. 二次非剩余不透明谓词与花指令（`+0x85f40`）

`JNI_OnLoad` 入口先算 `(4 * x² + 4) % 19`：

```
85f4c: mov  w8, #0xb9          ; x = 185
85f6c: mul  w8, w8, w8         ; x^2
85f74: lsl  w8, w8, #2         ; 4 * x^2
85f78: add  w8, w8, #0x4       ; 4 * x^2 + 4
85f7c: udiv/msub mod 19        ; (4*x^2 + 4) % 19
85f84: cbnz w8, 0x85fc0        ; 19 ≡ 3 (mod 4)，-1 是模 19 的二次非剩余，恒不为 0
85f88..85fbc: [56 字节不可解码/伪 SVE 垃圾字节]
85fc0: bl   0x85fd0            ; JNI_OnLoad 主体


```

这里利用了数论性质（素数 `p ≡ 3 (mod 4)` 时 `-1` 不是模 `p` 的二次剩余），主要用来破坏静态线性反汇编，动态轨迹中死分支不会执行。

#### 2. 偏移内联 `SVC #0`、指令自校验与 `/proc/self/exe` 架构检测

库内反调试相关的系统调用不走 libc，而是统一进入 `+0x11e74c`：调用方传入的系统调用号都加了 `0xe9`（233），函数入口再减去 `0xe9` 填入 `X8`。

更有意思的是，执行系统调用前，封装层会先调用 `+0x11e530` 对 `+0x11e74c..+0x11e778` 这段 11 条 ARM64 指令（44 字节）做运行期自校验，防止 Frida / Dobby / Substrate 直接给内联 `SVC` 桩打 Inline Hook：

```
; +0x11e540: 以 0x20210523 为初始种子，逐条读取 +0x11e74c 起的 11 条机器码
#002859 [+0x11e540]: mov  w19, #0x523
#002862 [+0x11e54c]: movk w19, #0x2021, lsl #0x10   ; h = 0x20210523
#002866 [+0x11e55c]: ldr  w10, [x9], #0x4           ; 读 +0x11e74c[i] (共 11 条, 44B)
#002867 [+0x11e560]: lsl  w11, w19, #0x8
#002868 [+0x11e564]: eor  w11, w11, w19, lsr #0x8   ; (h << 8) ^ (h >> 8)
#002869 [+0x11e568]: add  w10, w8, w10              ; insn + i
#002871 [+0x11e570]: eor  w19, w11, w10             ; h = ((h << 8) ^ (h >> 8)) ^ (insn + i)
...
#002970 [+0x11e5cc]: mov  w8, #0x768b
#002971 [+0x11e5d0]: movk w8, #0x312, lsl #0x10     ; 期望校验值 = 0x0312768b
#002972 [+0x11e5d4]: cmp  w19, w8
#002973 [+0x11e5d8]: b.eq +0x11e628                 ; 一致才放行


```

校验通过后，`JNI_OnLoad` 通过 `+0x11e74c` 发起 7 次内联 `SVC #0`（用 `runidbg-cli dump --seq-range` 可直接自动内联还原系统调用名与路径参数）：

```
#002437 [+0x11e76c]: svc #0x0 ; X0 <- 0x130 ; [SVC] SYS_openat("/proc/self/exe", flags=0x0) = 0x130


```

1.  `#2437` `SYS_openat (56, 传参 0x121)` 打开运行期解密的 `"/proc/self/exe"`；
2.  `#2806` `SYS_lseek (62)` → `#2829` `SYS_read (63)` 读取 `app_process64` 前 64 字节 ELF 头；
3.  读取完毕后，`+0xd0180` 会取出 `Elf64_Ehdr.e_machine`（偏移 `+0x12`）与 Android 四种常见架构逐一比对，用来识别 x86 模拟器或 Houdini 二进制转译环境：
    
    ```
    #002836 [+0xd0180]: ldrh w8, [sp, #0x1a]   ; 读 Elf64_Ehdr.e_machine -> 0xb7 (EM_AARCH64)
    #002837 [+0xd0184]: cmp  w8, #0x3          ; EM_386 (x86)
    #002839 [+0xd018c]: cmp  w8, #0x28         ; EM_ARM (armeabi-v7a)
    #002841 [+0xd0194]: cmp  w8, #0x3e         ; EM_X86_64 (x86_64)
    #002843 [+0xd019c]: cmp  w8, #0xb7         ; EM_AARCH64 (arm64-v8a) -> 置架构枚举 = 2
    
    
    ```
    
4.  `#3008` `SYS_close (57)` 关闭句柄；
5.  `#3539` `SYS_rt_sigprocmask (135)`、`#3671` `SYS_getpid (172)`、`#3687` `SYS_gettid (178)`、`#3705` `SYS_tgkill (131)`。

#### 3. `SIGRTMAX (64)` 自发信号、栈帧采样与 `siglongjmp` 状态校验

`+0xd04b0..+0xd0560` 这段信号控制流在完成非局部跳转的同时，还校验了信号分发链路完整性与栈帧返回地址：

![](https://bbs.kanxue.com/upload/attach/202612/939147_WZUW35KMNJTCCT4.png)  
_图 3：SIGRTMAX (64) 自发信号与 siglongjmp 状态校验时序_

1.  `+0xd04b0` 调用 `sigaction(64, &act, &oldact)`，设置 `sa_flags = SA_RESTART (0x10000000)`、处理器指向 `+0xd0aec`；
2.  `+0xd0500` 调用内置 `sigsetjmp(&jmpbuf @ +0x16fb70, 1)`（`+0x11f078`）保存寄存器上下文；
3.  首次返回（`w0 == 0`）后，向状态字 `[+0x1622f8]` 写入 `1`，调用 `sigprocmask(SIG_UNBLOCK, {64}, NULL)`，再调 `+0x10783c`（内部含 `bl +0x10786c; add x1, lr, #0x38; br x1` 的 PC 相对跳转花样）回溯当前栈帧把调用者返回地址存入 `[x19+0x50]`，随后通过内联 `SYS_tgkill(pid, tid, 64)` 给自己发信号；
4.  信号处理器 `+0xd0aec` 触发后，再次调用 `+0x10783c` 记录信号栈上的返回地址至 `.bss +0x16fb68`，确认状态字 `[+0x1622f8] != 3` 后将其改写为魔数 `0x4bd`（1213），最后尾跳 `siglongjmp(&jmpbuf, 1)`（`+0x11f0cc`）回到 `+0xd0504`（此时 `w0 == 1`），恢复原 `SIGRTMAX` 处理器继续执行。

如果离线仿真器直接吞掉 `tgkill` 而不派发信号，或者强行修改 `sigsetjmp` 返回值跳过信号处理器，`.bss +0x1622f8` 里就不会出现 `0x4bd`，后续校验会直接报错。真机录制不需要改任何控制流，走真实内核信号栈就能自然通过。

#### 4. 冷启动阶段的两类运行期字符串混淆

冷启动轨迹里先出现两类运行期字符串解密（2.6 节反扫 `.rodata` 时还会补出 `0xdeadbeef` 家族的 LCG 流与 CBC-XOR 链两种变体）：

*   **`lite_sign` 32 位词解密（`+0xfeea4`）**：从 `.rodata` 按 4 字节读取密文，先异或固定密钥 `0xdeadbeef` 再循环右移 23 位（`ROR32(word ^ 0xdeadbeef, 23)`），循环步长 `i += 4` 被替换成了 MBA 恒等式 `((i << 1) & 8) + (i ^ 4)`。以请求头 `"O-BRUC-NTID"` 为例（`.rodata +0x3156c`）：
    
    ```
    #207421 [+0xfeea4]: ldr w12, [x1, w10, sxtw]   ; word0 = 0x79049ff9
    #207423 [+0xfeeac]: eor w11, w12, w8           ; 0x79049ff9 ^ 0xdeadbeef = 0xa7a92116
    #207424 [+0xfeeb0]: ror w11, w11, #0x17        ; ROR32(0xa7a92116, 23) = 0x52422d4f ("O-BR")
    ; 后续两词: 0x740aa84e -> "UC-N", 0x74ad9ccb -> "TID\0"，解密后缓存至 .bss +0x171e98
    
    
    ```
    
*   **`CS.a` 懒加载反序解密（`+0x1093c0` / `+0xff0a0`）**：`CS.a` 的 JNI 反射签名（如 `"(Ljava/lang/String;)[B"`、`"getBytes"`、`"java/lang/Boolean"`、`"valueOf"`）在首次调用时才解密写入 `.bss +0x174374..+0x174410`，栈上临时拼装时还能看到反转串 `";naelooB"`（`"Boolean;"` 倒序）。

#### 5. 双进程 `ptrace` 硬件断点探测与耗时遥测

静态交叉引用定位到两处独立的反调试守卫：

*   **硬件观察点探测（`+0xb50a8..+0xb5260`）**：`fork()` 出子进程，先调 `prctl(PR_SET_DUMPABLE=4, 1)` 与 `prctl(PR_SET_PTRACER=0x59616d61 /*"Yama"*/, ...)`，再 `ptrace(PTRACE_TRACEME=0)` 配合 `SIGUSR2 (12)` 完成父子同步；随后 `opendir` / `readdir` 遍历 `/proc/<pid>/task` 下所有线程，逐个执行 **`ptrace(PTRACE_GETREGSET=0x4204, tid, NT_ARM_HW_WATCH=0x403, &iov)`** 读取 264 字节 ARM64 `user_hwdebug_state`，专门检测硬件观察点 / 硬件断点寄存器是否非零；
*   **异常信号探活（`+0xbb58c..+0xbb684`）**：加互斥锁后 `fork()` 子进程，对 `SIGTRAP (5)`、`SIGABRT (6)`、`SIGBUS (7)`、`SIGILL (4)`、`SIGSEGV (11)` 安装自定义信号处理，执行探针 `+0xbb3b0`，父进程按 50 ms 轮询回收；
*   **耗时上报**：每次 `lite_sign` 结束前（`#231640..#233452`）会解密 `"lite_sign"`、`"si_ts"`、`"{\"type\":\"%s\", \"duration\": \"%lu\"}"` 和 `"eventLogWrapper"`，将微秒级耗时经 JNI 回传 Java 层。

`calltree` 里耗时最多的三段调用是 `+0xfda68`（8,578 条）、`+0xfdb60`（5,505 条）和 `+0xfdae4`（4,112 条），三处都跳入同一个 41 KiB 解释器函数（`+0x75a60..+0x7fb34`），合计 18,195 条指令。要弄清这套解释器在做什么，可以从入口跳板、派发机制一路拆到 `decompile` 污点穿透。

#### 1. 入口跳板与虚拟机上下文布局

对比三个入口跳板的指令，三处入口遵循完全一致的 5 参数调用约定进入 `+0x75a60`：

```
; 以 VMP 调用 #3 (+0xfdae4) 为例：
sub  sp, sp, #0x330             ; 在栈上开辟 0x2f8~0x308 字节作为虚拟栈与寄存器堆空间
stp  x0, x1, [sp]               ; 保存原生入参 [in_ptr, out_ptr]
adrp/add x0, .rodata+0x31370    ; X0 = 字节码首地址 (调用#1:+0x31290, 调用#2:+0x31450, 调用#3:+0x31370)
mov  x1, sp                     ; X1 = 原生入参区指针
adrp/add x2, .data+0x14ea50     ; X2/X3 = 外部符号/常量表槽位
adrp/add x9, +0xfdcbc           ; VM-Exit 外部调用桥接桩地址
add  x8, sp, #0x320             ; vstack_top = 0x78784693e0
stp  x9, x8, [sp, #0x10]        ; [X4+0x00] = +0xfdcbc, [X4+0x08] = vstack_top
xpaclri                         ; 剥离 PAC 签名，拿到真实返回地址
str  lr, [sp, #0x20]            ; [X4+0x10] = stripped_lr
add  x4, sp, #0x10              ; X4 = 虚拟机初始化上下文
bl   +0x75a60                   ; 进入 VMP 解释器


```

进入 `+0x75a60` 后，解释器以 `vstack_top`（`0x78784693e0`）为基准向下划分出整块虚拟 CPU 上下文：

<table><thead><tr><th>相对 <code>vstack_top</code> 偏移</th><th>实测地址 (<code>tid11760</code>)</th><th>宿主寄存器</th><th>用途</th></tr></thead><tbody><tr><td><code>-0x130</code></td><td><code>0x78784692b0</code></td><td>写入 <code>R[29]</code></td><td>虚拟栈指针（<code>vSP</code> / <code>vFP</code>）</td></tr><tr><td><code>-0x120</code></td><td><code>0x78784692c0</code></td><td><strong><code>X21</code></strong></td><td>字节码程序计数器槽位（<code>vm_pc</code>，即 <code>bc_mem</code>）</td></tr><tr><td><code>-0x118 .. -0x18</code></td><td><code>0x78784692c8..+0x100</code></td><td><strong><code>X19</code></strong></td><td><strong>32 × 64-bit 虚拟寄存器堆 <code>vregs[0..31]</code></strong></td></tr><tr><td><code>-0xe0</code> (<code>R[7]</code>)</td><td><code>0x7878469300</code></td><td><code>vregs[7]</code></td><td>初始写入 VM-Exit 桥接哨兵 <code>+0xfdcbc</code></td></tr><tr><td><code>-0x20</code> (<code>R[31]</code>)</td><td><code>0x78784693c0</code></td><td><code>vregs[31]</code></td><td>初始写入调用者 <code>stripped_lr</code>（虚拟 <code>LR</code>）</td></tr></tbody></table>

也就是说，这是一套 **32 寄存器、64 位宽的类 ARM64 寄存器虚拟机**。

#### 2. 两级加密跳转表与 Handler 级不透明谓词

先用 `runidbg-cli vm --merge-by-bcmem` 扫一遍单次 VMP 窗口（如 VMP #3 `[#183509..#187620]`）：

```
$ runidbg-cli vm 0xde358_hit1_tid11760.rtrace --seq-range 183509..187620 --merge-by-bcmem --limit 5





```

全区间共检出 8 个共享同一 `bc_mem = 0x78784692c0` 的分布式 `br X8` / `br X10` 派发点，同时自动锁出了虚拟寄存器堆基址 `X19`（每槽 8B）。进一步顺着 `+0x7cf58` 和 `+0x75c88` 附近的轨迹指令往下看，就能还原出这套 VMP 完整的**两级派发、加密跳转表与哨兵退出流程**：

![](https://bbs.kanxue.com/upload/attach/202612/939147_B8JNBT2G7K782UJ.png)  
_图 4：liboecsec_ov.so 两级加密跳转表 VMP 派发与哨兵分流_

```
31     27 26     22 21     17 16     12 11      6 5       0
+--------+---------+---------+---------+---------+---------+
| Rm (5) | Rn (5)  | Ra (5)  | Rd (5)  | sub_op  | major   |
+--------+---------+---------+---------+---------+---------+
  >> 27    [26:22]   [21:17]   [16:12]   [11:6]    [5:0]


```

1.  **一级主类派发（`bits[5:0]`）**：每个 Handler 尾部取下一条 32 位虚拟指令字后，先做 `and x9, x9, #0x3f` 取低 6 位主类号，查加密跳转表 1（位于 `+0x14bb08`）。例如 `major = 0x18` 跳至访存与立即数处理（`+0x7ce88`），`major = 0x11` 跳至二级 ALU / 控制派发器 `+0x75c88`；
2.  **二级子操作码派发（`bits[11:6]`）**：进入 `+0x75c88` 后，解释器重新读取 32 位指令字 `w27`，通过 `ubfx x10, x27, #0x6, #0x6` 提取 6 位二级操作码，查加密跳转表 2（位于 `+0x14bd08`）。两张表取出的表项都不是明文地址，必须减去存放在 `[fp - 8]` 的运行期偏移密钥 `0x3c4ae`，才能算出真实 Handler 入口：
    
    ```
    #187166 [+0x75c90]: ldr  w27, [x8]                  ; 读 32 位指令字 0x08801751
    #187172 [+0x75ca8]: ubfx x10, x27, #0x6, #0x6       ; sub_op = bits[11:6] = 0x1d (29)
    #187175 [+0x75cb4]: add  x8, x8, x10, lsl #0x3      ; 查加密跳转表 2 (+0x14bd08 + 29*8)
    #187176 [+0x75cb8]: ldr  x8, [x8]                   ; 密文指针 0x78a0d354c6
    #187177 [+0x75cbc]: sub  x8, x8, x9                 ; 减去密钥 0x3c4ae -> +0x78018
    #187178 [+0x75cc0]: br   x8                         ; 跳入 EOR Handler
    
    
    ```
    
3.  **Handler 级对齐不透明谓词**：每个 Handler 开头（如 `#187179..#187194`）都插了约 16 条固定模式的恒真谓词：先用 `adrp/add` 取 `+0x75a60` 的运行期地址，计算 `~((addr + 1) & ~addr)`（因为代码 4 字节对齐，结果恒为 `0xfffffffe`），再与大常量做掩码累加并比较跳转。真正执行虚拟异或的指令只有 5 条，加上前置谓词和尾部派发，单条虚拟指令膨胀到了约 246 条 ARM64 指令。

#### 3. 精准指令位域提升与 VM-Exit 桥接分析

摸清真实的 6-bit 二级操作码布局后，直接把 `--layout 6:6,12:5,17:5,22:5,27:5` 传给 `runidbg-cli vm`，调用 #3 的 4,112 条原生指令被压缩成了极其干净的 13 步二级虚拟指令流：

```
$ runidbg-cli vm 0xde358_hit1_tid11760.rtrace --seq-range 183509..187620 \
    --dispatcher 0x78a0cf6cc0 --base-reg x19 --reg-count 16 --layout 6:6,12:5,17:5,22:5,27:5


```

```
## Handler 与二级 Opcode 1-to-1 映射（VMP 调用 #3 实测）
  op=14 -> +0x76c28 (hits=2)  指针/地址计算（装填外部函数地址 +0xfb874 与参数区）
  op=44 -> +0x77e48 (hits=1)  VM-Exit 调用前置准备
  op=50 -> +0x78178 (hits=1)  VM_CALL（带哨兵判定的间接调用）
  op=29 -> +0x78018 (hits=8)  EOR（R[Rd] = R[Rn] ^ R[Rm]，对应 8 字节掩码异或）
  op=30 -> +0x781a8 (hits=1)  VM_RET（带哨兵判定的虚拟返回）

## 虚拟寄存器变化轨迹（节选）
  step#0000 idx=#184105 h=+0x76c28 op=14 f=[0,2,1,2] | R[2]: -> 0x78a0d7c874 (+0xfb874 CRC32), R[4]: -> 0x8
  step#0001 idx=#184602 h=+0x76c28 op=14 f=[0,3,1,4] | R[4]: -> +0xfdcc8 (封送桩), R[5]: -> 0x7878469280 (参数包)
  step#0003 idx=#184851 h=+0x78178 op=50 f=[31,0,0,25] | 触发 VM-Exit 调用 +0xfb874(in, 8) -> 返回 CRC32
  step#0004..#0011      h=+0x78018 op=29 f=[Rd,0,Rn,Rm]| 8 次虚拟 EOR 逐字节输出掩码结果
  step#0012 idx=#187587 h=+0x781a8 op=30 f=[0,0,31,0]  | 命中 stripped_lr 退出虚拟机


```

顺着 `step#0003`（`op=50`）和 `step#0012`（`op=30`）往里看，能看到一套哨兵分流机制（`+0x781c8`），`VM_CALL` 和 `VM_RET` 共用同一个跳转判定入口：

*   从 `vregs[target_reg]` 读出目标地址后，先与 `[fp - 0x38]`（即 `+0xfdcbc`）比较：
    *   相等时说明命中 **VM-Exit 外部原生调用**。解释器把 `vregs[4]`（按签名生成的封送桩 `+0xfdcc8`）和 `vregs[5]`（虚拟栈上的参数包 `[+0xfb874, in_ptr, 8]`）装入 `X0`/`X1`，经 `blr +0xfdcbc` 跳到 `+0xfdcc8`，拆包执行原生 IEEE CRC32（`+0xfb874`），再把返回值写回虚拟寄存器堆；
*   不等时再与 `[fp - 0x40]`（调用者的 `stripped_lr`）比较：
    *   相等就直接跳到 `+0x7fb14` 退栈返回调用跳板，经 `+0xfdd60` 校验栈金丝雀（`[tpidr_el0 + 0x28]`）后退出；
*   两者都不等，则按虚拟机内部间接跳转更新 `vm_pc`。

#### 4. 用 `decompile --fold-rodata --verify-trace` 污点穿透并逐位验真

这几段 VMP 执行的是确定性字节运算。直接用 `runidbg-cli decompile --fold-rodata --verify-trace` 对输出缓冲做动态切片反编译（带上第二份轨迹交叉核对，防止把动态变量误折为常量），就能跨过解释器、两级跳转表和句柄谓词，借助 Known-Bits 与 VMP 字节打包展开直接还原出 100 节点精简 C 代码，并用 Trace 实测值做逐位校验：

```
$ runidbg-cli decompile 0xde358_hit1_tid11760.rtrace \
    --addr 0x7878469728 --len 8 --from-seq 183509 --at 187620 \
    --fold-rodata --verify-trace 0xde358_hit1_tid12619.rtrace


```

```
uint64_t decompiled_slice(const uint8_t *in_0, const uint32_t *sbox_0) {
    uint32_t t0 = sbox_0[(uint32_t)in_0[0] ^ 0xffu] ^ 0xffffffu;
    uint32_t t1 = sbox_0[(uint32_t)in_0[1] ^ (t0 & 0xffu)] ^ (t0 >> 8u);
    uint32_t t2 = sbox_0[(uint32_t)in_0[2] ^ (t1 & 0xffu)] ^ (t1 >> 8u);
    uint32_t t3 = sbox_0[(uint32_t)in_0[3] ^ (t2 & 0xffu)] ^ (t2 >> 8u);
    uint32_t t4 = sbox_0[(uint32_t)in_0[4] ^ (t3 & 0xffu)] ^ (t3 >> 8u);
    uint32_t t5 = sbox_0[(uint32_t)in_0[5] ^ (t4 & 0xffu)] ^ (t4 >> 8u);
    uint32_t t6 = sbox_0[(uint32_t)in_0[6] ^ (t5 & 0xffu)] ^ (t5 >> 8u);
    uint64_t t7 = (uint64_t)(uint8_t)~(sbox_0[(uint32_t)in_0[7] ^ (t6 & 0xffu)] ^ (t6 >> 8u));
    uint64_t t8 = t7 ^ 0x24ULL;  uint64_t t9  = t7 ^ 0x53ULL;
    uint64_t t10 = t7 ^ 0x71ULL; uint64_t t11 = t7 ^ 0xa9ULL;
    uint8_t out[8];
    out[0] = (uint8_t)(uint32_t)((uint64_t)in_0[0] ^ t8);
    out[1] = (uint8_t)(uint32_t)((uint64_t)in_0[1] ^ t8);
    out[2] = (uint8_t)(uint32_t)((uint64_t)in_0[2] ^ t9);
    out[3] = (uint8_t)(uint32_t)((uint64_t)in_0[3] ^ t9);
    out[4] = (uint8_t)(uint32_t)((uint64_t)in_0[4] ^ t10);
    out[5] = (uint8_t)(uint32_t)((uint64_t)in_0[5] ^ t10);
    out[6] = (uint8_t)(uint32_t)((uint64_t)in_0[6] ^ t11);
    out[7] = (uint8_t)(uint32_t)((uint64_t)in_0[7] ^ t11);
    return LOAD64_LE(out);
}



```

按同样方式把 32 字节摘要对应的 **4 组 8 字节变换**全部穿透并做 Python 逐位复算，结果如下（4 组均通过 `verify=PASS (bit-exact)`）：

<table><thead><tr><th>变换编号</th><th>入口偏移</th><th>实现方式</th><th>指令数</th><th>CRC32 输入字节序</th><th>输出字节序</th><th>掩码异或规则（<code>k = CRC32 &amp; 0xff</code>）</th><th><code>tid11760</code> 实测 <code>k</code></th></tr></thead><tbody><tr><td>变换 #1</td><td><code>+0xfc550</code></td><td>原生</td><td>75</td><td><code>[0,1,2,3,4,5,6,7]</code></td><td><code>[0..7]</code></td><td><code>out[i] = in[i] ^ k</code></td><td><code>0x35</code></td></tr><tr><td>变换 #2</td><td><code>+0xfda68</code></td><td>VMP</td><td>8,578</td><td><code>[6,2,4,7,1,0,5,3]</code></td><td><strong><code>[6,2,4,7,1,0,5,3]</code></strong></td><td><code>out[i] = in[P0[i]] ^ k</code>（输出随 <code>P0</code> 重排）</td><td><code>0x78</code></td></tr><tr><td>变换 #3</td><td><code>+0xfdae4</code></td><td>VMP</td><td>4,112</td><td><code>[0,1,2,3,4,5,6,7]</code></td><td><code>[0..7]</code></td><td>每 2B 分别异或 <code>k^0x24</code>、<code>k^0x53</code>、<code>k^0x71</code>、<code>k^0xa9</code></td><td><code>0xd4</code></td></tr><tr><td>变换 #4</td><td><code>+0xfdb60</code></td><td>VMP</td><td>5,505</td><td><code>[7,5,6,4,0,3,2,1]</code></td><td><code>[0..7]</code></td><td>每 2B 分别异或 <code>k^0x49</code>、<code>k^0xc3</code>、<code>k^0x5d</code>、<code>k^0xe4</code></td><td><code>0xb4</code></td></tr></tbody></table>

这 4 套变换并未固定绑定在某个 8B 槽位上。后面的双线程差分会证明，每次请求都会随机打乱调用顺序，再把调度序号打包写进内层载荷供服务端逆向还原。

#### 1. 前置密钥解密（`setLiteTokenInfoNative`，`+0x8653c`）

在 `+0x8653c` 的 RC4 窗口前后各导出一次 16 字节内存：

<table><thead><tr><th>阶段</th><th>内存地址</th><th>内容（16B）</th></tr></thead><tbody><tr><td>Base64 解码后的输入</td><td><code>0x7a64f15c40</code></td><td><code>2e 32 0f 72 22 75 7e 05 07 a2 87 f2 b5 f0 21 be</code>（原串 <code>"LjIPciJ1fgUHoofytfAhvg=="</code>）</td></tr><tr><td><code>.rodata</code> 硬编码 RC4 密钥</td><td><code>0x7a64f2c800</code></td><td><code>"oec_sec_token_ke"</code>（<code>+0x2ac6e</code>）</td></tr><tr><td>RC4 解密结果</td><td><code>0x7a64f20170</code></td><td><code>"e073aff8ef05a232"</code>（16B ASCII Hex，独立复算吻合）</td></tr></tbody></table>

解密出的 `"e073aff8ef05a232"` 存入全局状态，直接拼进后续请求的 SHA-256 输入。

#### 2. 七步签名流水线（`+0xde358` → `+0xfb8c0`）

![](https://bbs.kanxue.com/upload/attach/202612/939147_A4V49V2BXGJD4HE.png)  
_图 5：lite_sign 七步签名流水线_

1.  **SHA-256 #1（`#153618..#167644`）**：将 `path || query`（不含 `?`）`|| len_be16(query) || raw_md5(x-ss-stub) 或全零 (16B) || timestamp_ms_be64 (8B) || seq_be32 (4B) || flags (8B, 01 01 00 00 00 00 00 00) || lite_token ("e073aff8ef05a232", 16B) || 0x0001 (2B) || OEC-CS-EGL (37B)` 送入标准 SHA-256（总长恒为 `93 + len(path) + len(query)`，冷启动 `/vc/setting` 为 `11 + 122 + 93 = 226` 字节），产出 32B 摘要 `D1`（按 4B 拆为 8 词 `W1..W8`）；
2.  **8×4B 随机词置乱（`#167645..#168147`）**：随机生成 `1..8` 的排列 `P`，按 `P` 将 `W1..W8` 重排为 4 组 8B 块。例如 `tid11760` 中 `P = [5, 6, 8, 7, 3, 2, 1, 4]`，因此 4 组输入分别为 `W5||W6`、`W8||W7`、`W3||W2`、`W1||W4`；
3.  **4 组变换随机调度（`#168148..#187620`）**：随机生成 `1..4` 的排列 `A`，决定哪一组 8B 块调用 2.4 节中 4 套变换里的哪一套。`tid11760` 中 `A = [2, 1, 4, 3]`，即块 0 走 VMP #2（`+0xfda68`）、块 1 走原生 #1（`+0xfc550`）、块 2 走 VMP #4（`+0xfdb60`）、块 3 走 VMP #3（`+0xfdae4`）；
4.  **64B 内层明文拼装 + 双线程实测差分（`#187990..#189683`）**：用 `search --only-writes` 追踪 RC4 明文缓冲（`tid11760` 位于 `0x79d4ebaff0`，`tid12619` 位于 `0x79d4eb82e0`），可以把 **全部 64 字节逐字段完全拆开**：

<table><thead><tr><th>偏移</th><th>长度</th><th><code>tid11760</code> 实测字节</th><th><code>tid12619</code> 实测字节</th><th>字段语义与编码规则</th></tr></thead><tbody><tr><td><code>0x00</code></td><td>8B</td><td><code>d0 d0 d1 d1 d1 d1 d1 d1</code></td><td><code>c1 c1 c0 c0 c0 c0 c0 c0</code></td><td><code>flags[8]</code>（<code>01 01 00 00 00 00 00 00</code>）逐字节异或 <code>nonce_be32 &amp; 0xff</code>（T1=<code>0xd1</code>，T2=<code>0xc0</code>）</td></tr><tr><td><code>0x08</code></td><td>2B</td><td><code>00 00</code></td><td><code>00 00</code></td><td>保留字段</td></tr><tr><td><code>0x0a</code></td><td>4B</td><td><code>38 57 20 0e</code></td><td><code>10 19 57 22</code></td><td>8 词置乱表 <code>P</code>（十进制两两打包 <code>p[2i]*10 + p[2i+1]</code>）：T1=<code>[5,6,8,7,3,2,1,4]</code>，T2=<code>[1,6,2,5,8,7,3,4]</code></td></tr><tr><td><code>0x0e</code></td><td>32B</td><td><code>7e 44 29 87 ... 7e 0a 4c</code></td><td><code>a3 34 a9 14 ... 1d 90 87</code></td><td>4 组 8B 变换后的 32B 掩码摘要</td></tr><tr><td><code>0x2e</code></td><td>2B</td><td><code>15 2b</code></td><td><code>17 29</code></td><td>4 块算法调度序 <code>A</code>（十进制两两打包 <code>a[2i]*10 + a[2i+1]</code>）：T1=<code>[2,1,4,3]</code>，T2=<code>[2,3,4,1]</code></td></tr><tr><td><code>0x30</code></td><td>4B</td><td><code>00 00 00 02</code></td><td><code>00 00 00 02</code></td><td><strong>单调自增请求序号 <code>seq_be32</code></strong>（后文多请求实测证实按 <code>2 → 3 → ... → 8</code> 递增）</td></tr><tr><td><code>0x34</code></td><td>8B</td><td><code>00 00 01 a2 34 b6 9d 7c</code></td><td><code>00 00 01 a2 34 b6 cf 03</code></td><td>64 位毫秒时间戳（Big-Endian，两次请求相差 <code>12,679 ms</code>）</td></tr><tr><td><code>0x3c</code></td><td>2B</td><td><code>00 7a</code></td><td><code>00 7a</code></td><td><code>query</code> 字节长度（Big-Endian，不含 <code>path</code>；<code>/vc/setting</code> 为 <code>0x007a = 122</code>，商城接口实测为 <code>729..783</code>）</td></tr><tr><td><code>0x3e</code></td><td>2B</td><td><code>00 02</code></td><td><code>00 02</code></td><td>签名模式 / 校验槽位标识 <code>0x0002</code>（Big-Endian）</td></tr></tbody></table>

其中置乱表 `P` 和调度序 `A` 的打包代码（`#168066..#168091`）非常直观，直接用 `madd w8, w8, #10, w9` 把相邻两个数字压成 1 字节（例如 `5*10+6 = 56 = 0x38`，`2*10+1 = 21 = 0x15`）；`flags` 掩码（`#188016..#188027`）则直接拿本轮 4B 随机 Nonce 的最低字节做异或。

5.  **SHA-256 #2 密钥派生 + 全 64B RC4 + 动态后置异或（`#189909..#205893`）**：
    
    *   计算 `SHA256(seq_be32 || nonce4)`，取 `[2 : 18]` 这 16 字节作为 RC4 密钥；
    *   对 **全部 64 字节**明文执行标准 RC4 加密，随后在 `#200525..#205893` 对全部 64 字节密文逐字节异或 **`xor_mask = IEEE_CRC32(seq_be32 || nonce4) & 0xff`**（在 `tid11760` 中为 `CRC32(00000002 || 6895e3d1) & 0xff = 0x93`）；
    *   （_复核插曲_：最初只看 `tid11760` 信封末尾第 64 字节是 `0x00`，曾误以为内层只有 63 字节加 1 字节零填充。后来反查 `#204750..#204753` 才发现，`pt[63] = 0x02` 经过 RC4 恰好得出 `0x93`，再异或本轮 `xor_mask = 0x93` 才凑巧变成 `0x00`。）
6.  **90B 二进制信封与尾部 IEEE CRC32（`#205894..#206540`）**：
    
    <table><thead><tr><th>偏移</th><th>长度</th><th>实测字节 (<code>tid11760</code>)</th><th>说明</th></tr></thead><tbody><tr><td><code>0x00</code></td><td>2B</td><td><code>ab ef</code></td><td>固定魔数 <code>0xABEF</code></td></tr><tr><td><code>0x02</code></td><td>8B</td><td><code>01 01 01 00 03 09 00 01</code></td><td>协议版本 / 类型头</td></tr><tr><td><code>0x0a</code></td><td>4B</td><td><code>00 00 00 02</code></td><td><strong>自增请求序号 <code>seq_be32</code></strong>（与内层 <code>[0x30..0x33]</code> 一致）</td></tr><tr><td><code>0x0e</code></td><td>4B</td><td><code>68 95 e3 d1</code></td><td>4B Nonce（最低字节 <code>0xd1</code> 同时用于掩码 <code>flags</code>）</td></tr><tr><td><code>0x12</code></td><td>4B</td><td><code>00 00 00 40</code></td><td>密文长度（64B, Big-Endian）</td></tr><tr><td><code>0x16</code></td><td>64B</td><td><code>f8 3e 28 3e ... e8 4b 96 00</code></td><td><code>RC4(SHA256[2:18], pt64) ^ (CRC32(seq||nonce) &amp; 0xff)</code></td></tr><tr><td><code>0x56</code></td><td>4B</td><td><code>2a e2 4a 3c</code></td><td>标准 IEEE CRC32(<code>raw[0..86]</code>)，Big-Endian</td></tr></tbody></table>
7.  **Base64 编码与请求头写入（`#207420..#208940`）**：90B 信封经标准 Base64 编码为 120 字符，配合前面拆出的 `ROR32(word ^ 0xdeadbeef, 23)` 解密出 `"O-BRUC-NTID"` 写入 HTTP 请求头。
    

> **排错记录（`"33"` 尾字节的堆复用误导）**：最初用 `strings` 扫轨迹时，在某处堆缓冲区看到 120 字符 Base64 后面还跟着 `"33"`（长度 122B），一度以为尾部有 2 字节固定后缀。用 `runidbg-cli search --addr 0x79c4f81b70 --only-writes` 查了一遍写记录才弄清原因：
> 
> *   `#123923` 这块堆内存先存过 122B 的 URL query，正好以 `aid=1233` 结尾；
> *   `#190464` 释放后被 `malloc` 复用，写入 120B Base64 签名，末尾两字节自然还留着之前的 `"33"`。  
>     遇到疑似异常尾字节时，查一下地址写历史比盲猜协议稳妥得多。

#### 3. 电商业务实测与多请求纠偏：动态异或字节与 `srand(time(0))` 熵源

为了核实电商业务页是否切换到重型通道，追加 `+0x8652c`、`+0x1264b0`、`+0x11d9f0`、`+0x142270` 等 Hook，在真机搜索页切到 “购物” 标签，于同线程（`tid14743`）连续录下 7 次跨接口业务签名（以及 `setABSwitchNative +0x8652c` 的 8 条指令轨迹，证实其写 `.bss +0x170400 = 1`，与 `+0xde358` 分流标志 `+0x1707a8` 无关）。这轮多请求对比直接纠正了两处单轨迹误判，并定位到弱熵源：

1.  **用 `batch-diff` 与后向 `taint` 纠正 “固定 `0x93`” 和 “固定版本 `2`”**：  
    冷启动单轨迹里 `seq=2` 与后置 `0x93` 容易被误当成常量。用 `runidbg-cli batch-diff` 将 `hit1..hit7` 对齐到 Base64 入口 `+0xed0b4` 的 90B 输入缓冲，静态、单调与动态边界立刻分离：
    
    ```
    $ runidbg-cli batch-diff 0xde358_hit{1..7}_tid14743.rtrace \
        --pc +0xed0b4 --input --exact-len 90 --len 90
    
    
      +0x00..+0x0d ( 13B) [CONST] 固定值=[ab ef 01 01 01 00 03 09 00 01 00 00 00]
      +0x0d..+0x0e (  1B) [MONO ] 单调步进 start=0x02, step=+1
      +0x0e..+0x12 (  4B) [DYN  ] 动态/随机/密文/校验
      +0x12..+0x16 (  4B) [CONST] 固定值=[00 00 00 40]
      +0x16..+0x5a ( 68B) [DYN  ] 动态/随机/密文/校验
    
      +0x0d [MONO ]: [02, 03, 04, 05, 06, 07, 08]
      +0x0e [DYN  ]: [4e, 7c, 62, 72, 3b, 05, 4f]
    
    
    ```
    
    解包 7 份密文后又发现异或字节各不相同（`0xa3 / 0x26 / 0x58 / 0x58 / 0x49 / 0x70 / 0x37`），对 `hit1` 异或指令（`+0xfd498: eor w17, w16, w28`）的 `X28` 跑一次后向污点即可锁定来源：
    
    ```
    $ runidbg-cli taint 0xde358_hit1_tid14743.rtrace --mode backward --reg x28 --from-seq 220000 --at 243958
    
    
      [ORIGIN: HLE rand() 
    
    
    ```
    
    由此确认 `xor_mask = IEEE_CRC32(seq_be32 || nonce4) & 0xff`，同线程 7 次跨接口请求（`seq = 2..8`，`query` 长 `122..756`）7/7 逐位验真通过。
2.  **`srand(time(0))` 秒级弱种子与未登录路由边界**：沿 `HLE rand()` 往前翻调用记录，单次 `lite_sign` 连续执行 3 次 `time(NULL) + srand(t)`（`+0xfc018`、`+0xfc0f0`、`+0xfc9ac`），Fisher-Yates 加法在 `+0xfdd34` 中用 `2*(a|b) - (a^b)` 混淆；因 3 次调用落在同一秒（`t = 0x6b0fa2a3`），首轮 `rand()` 与最终 4B Nonce 完全相同。同期挂载的 `+0x1264b0`、`+0x11d9f0`、`+0x142270` 均零命中，确认 5 类电商浏览接口均走 `lite_sign`。

#### 4. 跨状态对照排查：登录态商城轨迹如何定位剩余边界细节

登录测试账号后挂满 12 处 QBDI Hook 录制 14 份轨迹（含同线程 `tid22225` 连续 9 次商城请求，`seq = 2..10`，9/9 验真；账号凭证均已脱敏），与游客态横向对照后补齐了最后三处边界：

1.  **用访问序号区间判定新增请求头作用域**：登录态从 `hit2` 起新增 `x-bd-kmsv: "0"` 与 81B `x-bd-client-key`，查两者的访存序号全部落在阶段 A 归一化区间（`#235..#129171`），而 `lite_sign`（`+0xfdda8`）在 `#187098` 之后才启动且未触碰这两个头；结合 `+0x1707a8 == 0`，确认 KMS/AES 与 Navi WASM 仍处于休眠态。
2.  **用 `search --pc +0x100628` + `regs --at` 批核 `SHA-256 #1` 入口**：跨不同长度请求导出 `X0`/`X1` 缓冲，确认 2B 大端长度严格等于 `len(query)`（不含 `path`：`763` 对应 `0x02fb`，`122` 对应 `0x007a`）；无 `x-ss-stub` 的 GET 请求（`hit9`）在 16B MD5 槽位填全零 `0x00 * 16`，而非空串 MD5。
3.  **验证凭证解耦与耗时来源**：登录前后 `setLiteTokenInfoNative`、`CS.a` 开关与 `flags`/`mode` 不变，`Cookie` 不进 `SHA-256 #1`；`hit8` 相比 `hit1` 多出的 ~4.1 万条指令全部花在阶段 A 归一化新增请求头上。

#### 5. 离线轨迹样本核验代码（只读验真）

下面是一段用于核对实测轨迹样本的独立 Python 验算代码（覆盖 4 组 VMP / 原生块、`O-BRUC-NTID` 字符串解密以及 `hit1` 90B 外层信封 + 动态 `xor_mask` 完整还原），全部断言均与真机轨迹逐位一致：

```
import base64, hashlib, struct, zlib

def rc4(key: bytes, data: bytes) -> bytes:
    s = list(range(256))
    j = 0
    for i in range(256):
        j = (j + s[i] + key[i % len(key)]) & 0xff
        s[i], s[j] = s[j], s[i]
    i = j = 0
    out = bytearray()
    for b in data:
        i = (i + 1) & 0xff
        j = (j + s[i]) & 0xff
        s[i], s[j] = s[j], s[i]
        out.append(b ^ s[(s[i] + s[j]) & 0xff])
    return bytes(out)


def verify_vmp_blocks():
    b0_in = bytes.fromhex("7f7c3c6d514706ff")
    p0 = [6, 2, 4, 7, 1, 0, 5, 3]
    b0_perm = bytes(b0_in[i] for i in p0)
    k0 = zlib.crc32(b0_perm) & 0xff
    assert bytes(b ^ k0 for b in b0_perm).hex() == "7e44298704073f15"

    b1_in = bytes.fromhex("ea726916219bf7d7")
    k1 = zlib.crc32(b1_in) & 0xff
    assert bytes(b ^ k1 for b in b1_in).hex() == "df475c2314aec2e2"

    b2_in = bytes.fromhex("9d5a217d36c0a978")
    p2 = [7, 5, 6, 4, 0, 3, 2, 1]
    k2 = zlib.crc32(bytes(b2_in[i] for i in p2)) & 0xff
    m2 = [0x49, 0x49, 0xc3, 0xc3, 0x5d, 0x5d, 0xe4, 0xe4]
    assert bytes(b2_in[i] ^ k2 ^ m2[i] for i in range(8)).hex() == "60a7560adf29f928"

    b3_in = bytes.fromhex("7abc06c740db7731")
    k3 = zlib.crc32(b3_in) & 0xff
    m3 = [0x24, 0x24, 0x53, 0x53, 0x71, 0x71, 0xa9, 0xa9]
    assert bytes(b3_in[i] ^ k3 ^ m3[i] for i in range(8)).hex() == "8a4c8140e57e0a4c"


def verify_str_cipher():
    ror32 = lambda v, r: ((v >> r) | (v << (32 - r))) & 0xffffffff
    words = [0x79049ff9, 0x740aa84e, 0x74ad9ccb]
    plain = b"".join(ror32(w ^ 0xdeadbeef, 23).to_bytes(4, "little") for w in words)
    assert plain == b"O-BRUC-NTID\x00"


def verify_hit1_envelope():
    b64 = "q+8BAQEAAwkAAQAAAAJOzGsbAAAAQAdKJYgtwotxIDapl9fmWllropgYLqDlT9Dy0NeqgZc2cJlcZC2szhCuGRSvu5Rat3bggZKGaaixwZDwe9IM9DbiE6Nf"
    raw = base64.b64decode(b64)
    assert raw[:2] == b"\xab\xef" and zlib.crc32(raw[:86]) == struct.unpack_from(">I", raw, 86)[0]
    xor_mask = zlib.crc32(raw[10:18]) & 0xff
    key = hashlib.sha256(raw[10:18]).digest()[2:18]
    pt64 = rc4(key, bytes(b ^ xor_mask for b in raw[22:86]))
    assert xor_mask == 0xa3
    assert struct.unpack_from(">I", pt64, 48)[0] == 2     
    assert struct.unpack_from(">H", pt64, 60)[0] == 729   
    assert struct.unpack_from(">H", pt64, 62)[0] == 2     

verify_vmp_blocks()
verify_str_cipher()
verify_hit1_envelope()


```

动态录制总有覆盖不到的业务分支（比如风控主动上报、高敏交易或服务端下发字节码）。面对 1.45 MB 的 stripped SO，逐个函数翻看静态代码耗时太长，更稳妥的做法是把 Trace 里已经确认的单点特征当 “钥匙”，批量反扫全库。

#### 1. 顺着 `0xdeadbeef` 解密特征反扫 333 个解密桩

前面在 `lite_sign` 轨迹里抓到了 `ROR32(word ^ 0xdeadbeef, 23)` 字符串解密。直接以常量 `0xdeadbeef` 的指令装填模式扫一遍 `.text`，一共检出 333 个字符串解密桩（1,099+ 调用点），归纳出同源的 3 套 32 位词解密变体：

*   **变体 A（ROR32）**：`ROR32(word ^ 0xdeadbeef, 23)`（如 `O-BRUC-NTID`、`OEC-CS-EGL`、`X-TTS-CSID`、`X-BD-KMSV`）；
*   **变体 B（LCG 流，`+0xdc734`）**：`state = state * 0x08088405 + 1`，`word ^ state`（如 `oec-cs-si-b`、`X-BD-CLIENT-KEY`、`X-OECSEC-MODE`）；
*   **变体 C（CBC-XOR 链，`+0x127fd8` / `+0xdf808`）**：`plain[i] = cipher[i] ^ prev_cipher ^ 0xdeadbeef`（如 `"oec_vm_sign_default"`、`"entry"`、`"4000"`、兜底密钥 `"69da3f9275afab84"`）。

拿第一套规则对整个 `.rodata`（`+0x244a0..+0x37333`）按 4B 步长离线滑窗批量解密，十几行脚本就能还原出 477 条原本在 `strings` 里完全不可见的隐藏字符串：

```
import struct, re


ror32 = lambda v, r: ((v >> r) | (v << (32 - r))) & 0xffffffff
ro = open("liboecsec_ov.so", "rb").read()[0x244a0 : 0x244a0 + 0x12e93]
dec = b"".join(
    struct.pack("<I", ror32(struct.unpack_from("<I", ro, i)[0] ^ 0xdeadbeef, 23))
    for i in range(0, len(ro) - 3, 4)
)
for m in re.finditer(rb"[ -~]{6,}", dec):
    print(f"+0x{0x244a0 + m.start():05x}: {m.group().decode()}")


```

#### 2. 以解密字符串与解释器入口做交叉引用，拼出全库轮廓

拿到明文偏移后，再做三类低成本静态交叉引用（字符串引用、`bl +0x75a60` VMP 入口引用、`.init_array` 工厂注册引用），就能迅速把未触发的子系统脉络补齐（以下仅概括结构定位）：

*   **四组并行加密 / 签名头分工**：① `O-BRUC-NTID`（`+0xd5b40 → +0xfdda8`，Native + VMP 轻量签名）；② `OEC-CS-EGL` / `oec-cs-si-b`（37B 移位编码 UUID v4 入参 + `"1"→"2"` 通道状态标）；③ `X-TTS-CSID`（`CSModuleID=7`，`+0x1264b0` 懒解密 `"oec_vm_sign_default"`/`"entry"`，桥接内置 **Navi WebAssembly/WASI 运行时**与 VMP `+0xf781c`/`+0xf7ab4` 热下发出签）；④ `X-BD-CLIENT-KEY` / `X-BD-KMSV` (`"4000"`) / `X-OECSEC-MODE`（`+0xdc43c` 初始化，经 AB 分支 `+0xddedc` 衔接 `+0x11d9f0` 的 `AES-128-GCM`/`AES-192-ECB` 传输加密）。
*   **19 处 VMP 分布与 5 组 `CSModuleID` 工厂**：全库对 `+0x75a60` 解释器共有 19 处 `bl` 入口（`lite_sign` 只占 3 处，其余分布在反分析自检 `+0xd0354`、`X-TTS-CSID` 签名簇及密码学辅助簇）；`.init_array` 172 项构造器中检出 5 处 `GECCS0_SubstringManager2::cs_indexOf` 注册（`CSModuleID = 1, 2, 3, 6, 7`）。
*   **风控采集面与内置 WASM**：批量解密的 Protobuf 描述符（`CSRiskInfoRequest` 等）覆盖硬件 Key Attestation / Knox / Widevine、反 Hook 与完整度自检（`libcHash`/`/proc/self/maps`）、无障碍 / 外挂点击监测与多厂商 OEM 反射探测；`.rodata +0x244a0` 另驻留完整 Navi WASM/WASI 运行时（200+ libc/OS 宿主桥接表），用于云端热更新重型风控逻辑。

先看 `libmetasec_ov.so` 的静态 ELF 轮廓：

*   **基础属性**：2,082,448 字节，AArch64 ELF64，`stripped`，开启 `BIND_NOW`，GNU Build-ID 为 `51c401d0cb66bd1d82c8c1e0ad8e6017617a6407`（`sha256: ef69ccf6…`），`.text` 长 1,393,312 字节、`.rodata` 长 144,630 字节。
*   **动态依赖（`DT_NEEDED`）**：`liblog.so`、`libnpth_dl.so`、`libm.so`、`libc++_shared.so`、`libdl.so`、`libc.so`。与 `liboecsec_ov.so` 直接耦合 Cronet 不同，这个库不直接挂接网络栈原生回调，所有业务都由 Java 层统一经 JNI 发起。
*   **导出表与静态自注册**：未保留 `.comment` 与符号表，动态导出中除 `JNI_OnLoad`（`+0x4f1b0`）外只剩 11 个标准 C++ vtable 与段边界符号；`.init_array`（`+0x1e4ac0`）长 1,184 字节，包含 **148 个静态构造器**，加载阶段完成内部命令表与状态机装配。
*   **单入口路由与对抗面**：初始化、端侧环境采集与 HTTP 四头出签（`X-Gorgon` / `X-Khronos` / `X-Argus` / `X-Ladon`）共用同一个 JNI 命令分发入口 **`+0x120be0`**（按 `W2` 传入的 `cmd_id` 路由）。库内同时布设了 189 处内联 `SVC #0`、148 处分布式 `br X15` 虚拟指令派发点，且整个 `.text` 段不含任何原生 ARM64 `ROR`/`EXTR` 指令，分组轮换全部落入自定义 VM 或位操作展开中。

#### `libmetasec_ov.so` 整体结构

![](https://bbs.kanxue.com/upload/attach/202612/939147_424GQS2S5JMQZ6Y.png)  
_图 6：libmetasec_ov.so 整体模块与四头调度架构_

#### 单入口过滤采集配置

因为 `+0x120be0` 在冷启动期间会被高频初始化命令（`0x04000001`）反复命中，不加过滤直接全量录制会迅速耗尽单次命中上限并淹没业务轨迹。在 `runidbg-zygisk 0.6.0` 里，利用入口寄存器过滤（`filter`）、按命令号去重（`unique_reg`）以及探针模式热切换（`mode: "probe"` 配合 `scripts/zygisk-trace.sh`），可以直接筛掉高频初始化噪音，只捕获目标命令路径：

```
{
  "package_name": "com.example.target",
  "target_libs": ["libmetasec_ov.so"],
  "auto_include_app_deps": true,
  "start_paused": true,
  "hooks": [
    {
      "lib": "libmetasec_ov.so",
      "offset": "0x120be0",
      "backend": "qbdi",
      "filter": "w2 != 0x04000001",
      "unique_reg": "w2",
      "max_hits": 40,
      "mode": "probe"
    }
  ],
  "trace_level": "full",
  "max_insns": 2500000,
  "error_fallback": "native",
  "shadow_return": true,
  "stealth": true
}


```

真机侧分诊按 `cmd_id` 很快把热路径拆清楚；对于单次高达 424 万条指令的完整四头出签，再结合同哈希 `.so`（`ef69ccf6…`）在 `runidbg 0.6.0` 下补录多组不同时间戳的全量轨迹（`x4.trace`、`argus.trace`、`argus2.trace`），即可把真机环境观测与可控时间戳差分串成一条线。

先用 `runidbg-cli triage` 配合 `regs --at 0` 对真机按命令号归类，区分出三类调用路径：

<table><thead><tr><th>路径类型</th><th>入口 / <code>cmd_id</code></th><th>指令数</th><th>主要外部事件 / 密码学特征</th></tr></thead><tbody><tr><td>初始化配置加载</td><td><code>+0x120be0</code> (<code>0x04000001</code>)</td><td>863,861</td><td><code>MD5</code>、<code>TEA/XTEA</code>、<code>SHA-1</code>、<code>RC4</code></td></tr><tr><td>端侧采集与上报</td><td><code>+0x120be0</code> (<code>0x02000002</code>)</td><td>~147,000</td><td>7 次内联 <code>SVC #0</code>、<code>MD5 ×2</code>、<code>RC4</code>、<code>SHA-1</code>、<code>TEA/XTEA</code></td></tr><tr><td>完整四头签名 (<code>x4.trace</code>)</td><td><code>+0x120be0</code> → <code>+0x8bae0</code></td><td>4,243,748</td><td>43 个密码学窗口（含 <code>SM3</code>、<code>Simon-128</code>、<code>AES-256-CBC</code>、变体 <code>RC4</code>、分布式 VM）</td></tr></tbody></table>

对 4,243,748 条指令（含 797,951 条访存扩展事件）的 `x4.trace` 跑 `runidbg-cli crypto-scan`，一条命令扫出全部 **43 个密码学窗口**，核心函数偏移与真机轨迹逐一吻合：

```
$ runidbg-cli crypto-scan x4.trace

  MD5              [#0146790..#0157892] pc=+0x164f90 hits=47   | in=[0x500056c0[1093B]]
  SM3              [#0388956..#0455701] pc=+0xa28e8  hits=2643 | consts=[0x7380166f, 0x79cc4519, ...]
  SHA-1            [#1106284..#1109300] pc=+0x16773c hits=13   | consts=[0x5a827999, 0x6ed9eba1, ...]
  RC4 (256B-State) [#1106380..#1123041] pc=+0x167668 hits=1134 | in=[0x500067a4[281B], 0x401a7e70[256B]]
  SM3              [#1781685..#1789588] pc=+0xa28e8  hits=307  | in=[0x500065c0[68B]]
  Simon-128        [#1836327..#1838071] pc=+0x9ca2c  hits=2    | consts=[0x046d678b, 0x3dc94c3a]
  AES              [#3997395..#3998913] pc=+0x163078 hits=7    | consts=[0xc66363a5, 0xf67b7b8d]
  MD5              [#4108266..#4108398] pc=+0x164f90 hits=14   | in=[0x50005660[8B]]


```

<table><thead><tr><th>算法</th><th>函数偏移</th><th>真机 / 全量口径</th><th>对应职责</th></tr></thead><tbody><tr><td><code>MD5</code></td><td><code>+0x164f90</code></td><td>一致</td><td><code>query</code> 摘要（<code>X-Gorgon</code>）与前缀 +<code>aid</code> 轮表材料（<code>X-Ladon</code>）</td></tr><tr><td><code>TEA/XTEA</code></td><td><code>+0x15bea0</code> / <code>+0x15c170</code></td><td>一致</td><td>内部配置与参数混淆</td></tr><tr><td><code>SHA-1</code></td><td><code>+0x16773c</code></td><td>一致</td><td>环境与上下文摘要</td></tr><tr><td><code>RC4</code></td><td><code>+0x167668</code> / <code>+0x9a774</code></td><td>一致</td><td>状态流加密 / <code>X-Gorgon</code> 缺回写变体 RC4</td></tr><tr><td><code>SM3</code></td><td><code>+0xa28e8</code></td><td>仅签名路径</td><td><code>X-Argus</code> 密钥与消息摘要（3 个窗口）</td></tr><tr><td><code>Simon-128</code></td><td><code>+0x9ca2c</code> / <code>+0x9cae4</code></td><td>仅签名路径</td><td>公共 8B PRNG / <code>X-Argus</code> 注入流生成</td></tr><tr><td><code>AES-256-CBC</code></td><td><code>+0x1637bc</code> / <code>+0x163078</code></td><td>仅签名路径</td><td><code>X-Argus</code> 288B 明文加密（4×T-Table <code>@ +0x1a5a54..+0x1a6654</code>）</td></tr></tbody></table>

再跑 `runidbg-cli calltree x4.trace --max-depth 7 --min-insns 15000` 并配合 `search --ascii` 锚定四个输出串（`"8404"`、`"Th7gB6b5"`、`"e9G0o6fI"`），立刻把 424 万条指令切成四段互不重叠的签名流水线（均经 `+0x8bae0` 通过跳板 `+0x184944` 调度）：

```
[#0000000..#4243747]  +0x120be0 -> +0x120d90 -> +0x5ef48 -> +0xa1c54 -> +0x8bae0
  ├── [#0146260..#0255461]   109,202 insns ( 2.6%)  +0x9b64c   X-Gorgon  (#248112 写出 "8404...")
  ├── [#0310885..#0313747]     2,863 insns ( 0.1%)  +0x9c320   X-Khronos (十进制时间戳)
  ├── [#0348809..#4052719] 3,703,911 insns (87.3%)  +0x97eb8   X-Argus   (#4010220 写出 "e9G0o6fI...")
  └── [#4052720..#4242263]   189,543 insns ( 4.5%)  +0x53fec   X-Ladon   (#4221094 写出 "Th7gB6b5...")


```

在进入具体算法前，还可以先用两条低开销命令把 “常量材料” 和“业务入参依赖”定下来：

1.  **跨运行常量判定（`mem`）**：在真机 `hit9` 与离线 `x4.trace`（不同时间戳）的 RC4 窗口中，用 `runidbg-cli mem` 导出 288B 输入缓冲（真机 `0x7a44f6f714`），两者均以 `e0 58 a7 7e 81 6f 3f 48 24 bc 1c db e1 c3 64 ba …` 开头且逐字节相同，可直接判定为固定密钥材料并排除出逐请求动态推导；
2.  **后向污点拉出 `aid` 依赖链（`taint`）**：对真机 RC4 输出缓冲（`0x785737ec20`）做后向污点，不必通读混淆代码就能看到 `aid` 经字节序反转进入加密流：
    
    ```
    $ runidbg-cli taint hit9.rtrace --mode backward --addr 0x785737ec20 --len 16 --at 215666
    
      
      
      
    
    
    ```
    

四组签名头的输出形态与长度如下：

<table><thead><tr><th>参数</th><th>长度</th><th>形态</th><th>组成</th></tr></thead><tbody><tr><td><code>X-Khronos</code></td><td>10</td><td>十进制时间戳</td><td>裸值（<code>+0x9c320</code>）</td></tr><tr><td><code>X-Gorgon</code></td><td>52</td><td>26 字节 hex</td><td><code>84 04 ‖ ptr16 ‖ 00 00 ‖ 20B 体</code>（<code>+0x9b64c</code>）</td></tr><tr><td><code>X-Ladon</code></td><td>48</td><td>36 字节 base64</td><td><code>4B 前缀 ‖ 32B 体</code>（<code>+0x53fec</code> 分布式 VM）</td></tr><tr><td><code>X-Argus</code></td><td>388</td><td>290 字节 base64</td><td><code>2B 头 ‖ AES-256-CBC(288B 明文)</code>（<code>+0x97eb8</code> + 分布式 VM）</td></tr></tbody></table>

#### 1. 公共底座：`MD5(query)` 与 `Simon-128` 8B PRNG（`+0x9ca2c`）

除 `X-Khronos` 外，其余三者共享两个底座：`MD5(query)`（只取 query，不含 scheme/host/path）与 `+0x9ca2c` 的 8 字节 Simon-128 轮密钥 / PRNG 递推。`crypto-scan` 在 `#1836327` 已标出常量 `0x3dc94c3a046d678b`（`+0x9ca48: movk x24, #0x3dc9, lsl #0x30`），对单步写回输出（`0x500065d0`，8B）直接跑 `decompile --fold-rodata`：

```
$ runidbg-cli decompile x4.trace --addr 0x500065d0 --len 8 --from-seq 1836325 --at 1836545 --fold-rodata


```

```
uint64_t decompiled_slice(const uint8_t *in_0) {
    uint64_t t0 = LOAD64_LE(in_0 + 8) ^ ROTR64(LOAD64_LE(in_0 + 24), 3ULL);
    uint64_t t1 = (t0 ^ (LOAD64_LE(in_0) ^ 0xfffffffffffffffdULL)) ^ ROTR64(t0, 1ULL);
    return t1; 
}


```

结合 `+0x9ca68..+0x9ca78` 的循环取位（`lsr x10, x24, (i % 62); and w10, w10, #1; orr x10, x10, #0xfffffffffffffffc`，首步 `i=0` 恰好算出 `0xfffffffffffffffd`），立即还原出完整的 8B PRNG 递推式：

```
bit  = (0x3dc94c3a046d678b >> (i % 62)) & 1
mask = 0xFFFFFFFFFFFFFFFC | bit
t    = s1 ^ ror64(s3, 3)
s3_n = (s0 ^ mask ^ t) ^ ror64(t, 1)



```

三个参数对这两套公共底座的分工明确：`X-Gorgon` 只取 `MD5(query)[:4]` 作 20B 明文种子；`X-Ladon` 取 `rand[10]` 作 4B 前缀并把 `prefix ‖ aid` 再做一次 MD5 扩展成 68 项轮函数表；`X-Argus` 不走 MD5，而是改用 SM3 并密集消费 `rand[2..9]` 等 10 余个 PRNG 输出字。

#### 2. `X-Gorgon`（`+0x9b64c`）：`dump` 定位缺回写变体 RC4 + `decompile` 还原后置位变换

用 `search --bytes b6098172a8d69f5e --only-writes` 锁定 20B 密文体地址 `0x50005406`（完整 26B 帧位于 `0x50005400`：`84 04 ‖ ptr16(2B LE) ‖ 00 00 ‖ 20B 体`），再用 `search --addr 0x50005406 --len 4 --only-writes` 调出它的写历史，整个三阶段原位加工过程可以直接画成数据流：

![](https://bbs.kanxue.com/upload/attach/202612/939147_SFSYWU5YPR3A6Q4.png)  
_图 7：X-Gorgon 20B 密文体三阶段原位加工流程_

```
#242944..#242956 [+0x17d494] 写入 20B 初始明文: [f6 f0 cd 9f ...] = MD5(query)[:4] || 0x00*8 || 20 04 03 05 || khronos_be32
#243062..#243302 [+0x9a7d8]  写入变体 RC4 输出: [6b 0c 87 2e ...]
#244705          [+0x9ab88]  原位改写 0x50005406: 0x6b -> 0xb6 (nibble_swap)
#244748          [+0x9ac48]  原位改写 0x50005406: 0xb6 -> 0xba (^ 0x0c)
#244826          [+0x9af1c]  原位改写 0x50005406: 0xba -> 0xb6 (位重排 ^ 0xeb)


```

1.  **定位变体 RC4 缺回写点（`dump --seq-range 243052..243062`）**：
    
    ```
    #243053 [+0x9a7b4]: ldrb w10, [x28, x9]   ; w10 = S[j] (0x75)
    #243054 [+0x9a7b8]: strb w10, [x28, x8]   ; S[i] = S[j]
    #243055 [+0x9a7bc]: strb w10, [x28, x9]   ; S[j] = S[j]  <-- 仍写 w10，缺少旧 S[i] 回写
    #243058 [+0x9a7c8]: add  w8, w8, w10      ; idx = (S[i] + S[j]) & 0xff
    #243061 [+0x9a7d4]: eor  w8, w8, w9       ; 0x9d ^ 0xf6 = 0x6b
    
    
    ```
    
    标准 RC4 的交换操作在 KSA 与 PRGA 两处均退化为单向覆盖 `S[i] = S[j]`，两条连续的 `strb w10` 直接把魔改点钉死。
    
2.  **后置三段逐字节变换一键反编译（`decompile --fold-rodata`）**：
    
    ```
    $ runidbg-cli decompile x4.trace --addr 0x50005406 --len 1 --from-seq 244650 --at 244850 --fold-rodata
    
    
    ```
    
    ```
    uint8_t decompiled_slice(const uint8_t *in_0, uint64_t arg_x26) {
        uint32_t t0 = (uint32_t)(uint8_t)((uint32_t)in_0[1] ^ (uint32_t)(uint8_t)(((uint32_t)in_0[0] >> 4u) | ((uint32_t)in_0[0] << 4u)));
        uint32_t t1 = ((t0 << 1u) & 0xffffffaau) | ((t0 >> 1u) & 0x55u);
        uint32_t t2 = ((t1 << 2u) & 0xffffffcfu) | ((t1 >> 2u) & 0x33u);
        return (uint8_t)((uint32_t)arg_x26 ^ (((t2 >> 4u) & 0xfu) | (t2 << 4u)));
    }
    
    
    
    ```
    
    4 行位精确 C 代码直接给出 `buf[i] = F(nibble_swap(buf[i]) ^ buf[(i + 1) % 20]) ^ 0xEB`（其中掩码 `0xAA/0x55`、`0xCC/0x33` 与半字节交换合起来即 8 位比特反转 `F(b)`，末字节回绕到已处理完的首字节）。
    

`X-Ladon` 的 34 轮分组加密与 `X-Argus` 的 72 轮 ARX72 全部跑在 `libmetasec_ov.so` 内置的同一套分布式自定义寄存器虚拟机上。相比 `liboecsec_ov.so` 集中在一个 41 KiB 函数内的两级派发器，这套 VM 把 `br X15` 间接跳转分散在 `.text` 的 148 个 Handler 末尾，单靠静态控制流图很难拼全，但用 `vm --merge-by-bcmem` 按字节码 PC 槽位归并后再切单轮反编译，整套结构与两条穿透路径都很清晰：

![](https://bbs.kanxue.com/upload/attach/202612/939147_9VUX5XYKNYBQAGH.png)  
_图 8：libmetasec_ov.so 分布式 br X15 自定义 VM 与双路径穿透_

#### 1. 分布式派发合并、虚拟机 ISA 与核心 Opcode 映射

先对 `X-Ladon` 区间 `#4110000..#4170000` 执行 `runidbg-cli vm --merge-by-bcmem`：

```
$ runidbg-cli vm x4.trace --seq-range 4110000..4170000 --merge-by-bcmem --limit 5



  handler=+0x56bfc | hits=68 | bc_step=[+4B×34, +8B×34]   <- 2 个 16B 分组 × 34 轮


```

一条命令就把 5 个分布式 `br X15` 派发点合并归档，并自动锁出 32×64-bit 虚拟寄存器堆基址 `X25`（每槽 8B）与 `2 × 34` 轮循环步长。在派发点 `+0x53fec` 采集 32 位指令字 `w11` 与跳转目标 `x15`，可以还原出与 `liboecsec_ov.so` 高度相似但派发扁平化的指令字位域布局：

```
31     27 26     22 21     17 16     12 11      6 5       0
+--------+---------+---------+---------+---------+---------+
| f4 (5) | f3 (5)  | f2 (5)  | f1 (5)  | opcode  | aux/tag |
+--------+---------+---------+---------+---------+---------+
  >> 27    [26:22]   [21:17]   [16:12]   [11:6]    [5:0]


```

去重后整条签名路径共命中 23 个 6-bit Opcode，其中核心算术、访存与循环移位 Handler 如下：

<table><thead><tr><th>Opcode</th><th>Handler 偏移</th><th>助记符</th><th>语义（寄存器堆 <code>R[0..31] @ X25</code>）</th></tr></thead><tbody><tr><td><code>4</code> / <code>8</code> / <code>25</code> / <code>28</code> / <code>43</code></td><td><code>+0x541d8</code> / <code>+0x54338</code> / <code>+0x5406c</code> / <code>+0x547b0</code> / <code>+0x54f4c</code></td><td><code>ASR</code> / <code>LSL</code> / <code>LSR</code></td><td>32/64 位算术与逻辑移位</td></tr><tr><td><code>12</code> / <code>15</code> / <code>27</code></td><td><code>+0x56cd8</code> / <code>+0x56ca8</code> / <code>+0x56f74</code></td><td><code>JMP</code> / <code>LOADPC</code> / <code>MOV</code></td><td>条件分支、取字节码 PC+4 与寄存器搬运</td></tr><tr><td><code>19</code> / <code>42</code> / <code>45</code> / <code>50</code></td><td><code>+0x57560</code> / <code>+0x55228</code> / <code>+0x55788</code> / <code>+0x55a34</code></td><td><code>MUL</code> / <code>ADD</code> / <code>ADD32</code> / <code>SUB</code></td><td>64 位乘法低半部与 64/32 位加减</td></tr><tr><td><code>20</code> / <code>21</code> / <code>32</code> / <code>49</code></td><td><code>+0x56968</code> / <code>+0x56afc</code> / <code>+0x56834</code> / <code>+0x56bfc</code></td><td><code>OR</code> / <code>AND</code> / <code>XOR</code></td><td>64 位按位逻辑运算（<code>+0x56bfc</code> 即 <code>X-Ladon</code> 68 次命中点）</td></tr><tr><td><code>36</code> / <code>55</code></td><td><code>+0x57174</code> / <code>+0x54e4c</code></td><td><code>LOADST</code> / <code>LOAD</code></td><td>栈槽与 <code>mem[R[f2] &lt;&lt; 3]</code> 查表读取</td></tr><tr><td><code>6</code> / <code>60</code></td><td><code>+0x56738</code> / <code>+0x565ac</code></td><td><code>SLT</code></td><td>无符号 / 有符号小于比较</td></tr><tr><td><code>63</code></td><td><code>+0x54a24</code></td><td><code>ROT</code></td><td>由 <code>tbnz w11, #0x1b</code> 分流为 <code>ROL</code> 或 <code>ROR(32 + f2)</code></td></tr></tbody></table>

#### 2. `X-Ladon`：切单轮窗口一行穿透 34 轮 Speck-128

摸清 VM 结构后，不需要逐条翻译整段字节码。用 `search --bytes a6f940e64aa2f8c6 --only-writes` 找到 VM 写回密文块的最后 4 轮写记录（`0x707fe4e8`，每轮稳定间隔 1,377 条原生指令：`#4165268 → #4166645 → #4168022 → #4169399`），只框住最后一轮 `[#4168023..#4169410]` 跑一次 `decompile --fold-rodata`，直接穿透 1,377 条 VM 解释指令，还原出一行 Speck-128 轮方程：

```
$ runidbg-cli decompile x4.trace --addr 0x707fe4e8 --len 8 --from-seq 4168023 --at 4169410 --fold-rodata


```

```
uint64_t decompiled_slice(const uint8_t *in_0, const uint64_t *sbox_0) {
    uint64_t t0 = sbox_0[4u];
    return ((ROTR64(sbox_0[6u], 8ULL) + t0) ^ LOAD64_LE(in_0)) ^ ROTR64(t0, 0x3dULL);
}



```

其中 `ROTR64(t0, 0x3d)` 等价于 `ROL64(r4, 3)`，完整单轮更新即：

*   `r6' = tab[k] ^ ((ror64(r6, 8) + r4) & M64)`；
*   `r4' = rol64(r4, 3) ^ r6'`。

前缀来自 PRNG 的第 11 个字（`rand[10]`），轮函数表 `tab[0..67]` 由 `MD5(prefix ‖ aid)` 的 **32 字节 ASCII 十六进制字符串**（用 `mem` 导出 `+0x164f90` 出口缓冲可直接核对字符范围落在 `0x30..0x66`，并非 16B 原始字节）按同一套 `(ror(s[1], 8) + s[0]) ^ k` / `ror(s[0], 61)` 递推生成，明文消息为 `f"{khronos}-{f6}-{aid}"` 切分的两块 16B 分组。

#### 3. `X-Argus` VM 段：VM-Exit 定位与 ARX72 可逆反解通道

再对 `X-Argus` 内部长达 215 万条指令的 VM 区间 `#1840000..#2200000` 跑同一条 `vm --merge-by-bcmem` 命令：

```
$ runidbg-cli vm x4.trace --seq-range 1840000..2200000 --merge-by-bcmem --limit 5



  +0x9cae4  x3 | sample: (0x500065b0, 0x50006a30, 0x50006c40)


```

这里立刻拿到两个关键结构：一是证实 `X-Argus` 复用同一套 `X25` 虚拟寄存器堆与 `+0x53fec` 解释器，二是自动抓出 VM 内部通过 **VM-Exit** 调出外部原生函数 `+0x9cae4`（Simon-128 轮扩展，生成 568B 注入流 `W`）的精确位置。

顺着 ARX72 轮函数继续往下拆，会发现每轮满足 `new_R6 = new_R5 = old_R7`，因此整套 72 轮变换严格可逆：

```
R7 = R5_next
R5 = R7_next ^ W[i] ^ g(R7)   
R6 = R7


```

借助这个可逆反解通道，就能直接从 VM 产出的 256B `body` 无损反解出库实际送入的 240B protobuf `msg`，免去在百万条混淆指令里手动拼装字段的开销。

#### 1. 前置密钥派生链：`SM3` 三次摘要与 `MD5` 拆半派生 `K/IV`

与 2.5 节先定位 `setLiteTokenInfoNative` 的密钥解密一样，拆解 `X-Argus` 前先用 `search --pc` 配合 `mem` 把密钥材料 `P`（32 字节，位于栈槽 `0x707fd920`，经 `memcpy` 依次搬运至 `0x500050e0` 和 `0x50005c90`）的去向全部核清。轨迹中 `+0x164f90`（MD5）与 `+0xa25cc` / `+0xa30f4`（SM3 finalize/update）的输入输出对照如下：

<table><thead><tr><th>派生节点</th><th>函数与调用次序</th><th>输入材料</th><th>实测输出（32B / 16B）</th><th>用途</th></tr></thead><tbody><tr><td><code>SM3 #1</code></td><td><code>+0xa25cc</code> (<code>n=1</code>)</td><td>129B 请求 <code>query</code></td><td><code>b7eeb7d0…33298fa7</code></td><td>请求参数摘要</td></tr><tr><td><code>SM3 #2</code></td><td><code>+0xa25cc</code> (<code>n=2</code>)</td><td>16 字节全零 <code>0x00 * 16</code></td><td><code>106e34a2…620ae6e8</code></td><td>空 Body 摘要</td></tr><tr><td><code>SM3 #3</code></td><td><code>+0xa25cc</code> (<code>n=3</code>)</td><td>68B <code>P ‖ 17d35860 ‖ P</code></td><td><code>2b722a74…4d32e5a0</code></td><td><code>d3</code>，送入 Simon-128 扩展 568B 注入流 <code>W</code></td></tr><tr><td><code>K_argus</code></td><td><code>+0x164f90</code> (<code>#14</code>)</td><td><code>P[0:16]</code> (<code>c02f250f…8d292a8b</code>)</td><td><code>8252970d959b06db102e17d85c0ec1af</code></td><td><code>X-Argus</code> AES 密钥材料</td></tr><tr><td><code>IV_argus</code></td><td><code>+0x164f90</code> (<code>#15</code>)</td><td><code>P[16:32]</code> (<code>74169aba…b5198163</code>)</td><td><code>4d207ea37a419f7d622f81c6a2f53594</code></td><td><code>X-Argus</code> AES 初始向量</td></tr></tbody></table>

三组 SM3 摘要与 GB/T 32907 标准实现逐位一致，确认底层哈希为标准 SM3 而非 SHA-256 或自定义压缩函数；紧随其后的第 16 次 MD5 调用输入恰好是 `b4a9380e || "1233"`，同步串联起了 `X-Ladon` 的 4B 前缀与 `aid`。

#### 2. `X-Argus` 六步签名流水线（`+0x97eb8`）

![](https://bbs.kanxue.com/upload/attach/202612/939147_QW4K2DWSWJ88A25.png)  
_图 9：X-Argus 六步签名流水线_

<table><thead><tr><th>步骤</th><th>内容</th><th>长度</th><th><code>runidbg 0.6.0</code> 定位锚点</th></tr></thead><tbody><tr><td>1</td><td><code>msg</code>：设备态与时间戳组装的 protobuf</td><td>240</td><td><code>#1781685</code> SM3 与 <code>#1836327</code> Simon-128 之后</td></tr><tr><td>2</td><td><code>body = ARX72(msg)</code>，注入流 <code>W = f(P, t)</code></td><td>256</td><td><code>#1840796..#3990000</code> 分布式 VM（<code>+0x53fec</code>）</td></tr><tr><td>3</td><td><code>payload = reverse(0x00×8 ‖ body) XOR mask(t)</code></td><td>264</td><td><code>#3990000..#3994070</code> 拼装入 288B 缓冲</td></tr><tr><td>4</td><td><code>plaintext = prefix(9) ‖ payload ‖ tail(15)</code></td><td>288</td><td><code>#3994241..#3994487</code> 写尾标 <code>0x0d</code> 与校验字节 <code>x</code></td></tr><tr><td>5</td><td><code>blob = header(2) ‖ AES-256-CBC(plaintext)</code></td><td>290</td><td><code>#3995281</code> <code>+0x1637bc(X0=keysched, X1=pt, X3=0x120)</code></td></tr><tr><td>6</td><td><code>X-Argus = base64(blob)</code></td><td>388</td><td><code>#4010220</code> <code>+0x152abc</code> 写出 Base64</td></tr></tbody></table>

#### 3. 多时间戳 `batch-diff` 切出 288B 明文骨架与尾部校验反编译

用 `search --pc libmetasec_ov.so+0x1637bc` 命中 AES-256-CBC 封装入口 `#3995281`，`regs --at 3995281` 读出 `X0 = 0x707fd750`（轮密钥表）、`X1 = 0x50006910`（288B 明文）、`X3 = 0x120`（288）。随后跨 3 份不同时间戳轨迹（`argus.trace` / `argus2.trace` / `x4.trace`）直接跑 `batch-diff`：

```
$ runidbg-cli batch-diff argus.trace argus2.trace x4.trace \
    --pc 0x401637bc --buf x1:x3 --input --len 288


  +0x00..+0x01 (  1B) [CONST] 固定值=[ec]                  <- prefix 魔数 0xEC
  +0x01..+0x05 (  4B) [DYN  ] 动态/随机/密文/校验          <- rand[9] (4B LE)
  +0x05..+0x06 (  1B) [CONST] 固定值=[01]
  +0x06..+0x08 (  2B) [DYN  ] 动态/随机/密文/校验          <- v0, v1
  +0x08..+0x09 (  1B) [CONST] 固定值=[18]
  ...
  +0x113..+0x118 ( 5B) [CONST] 固定值=[40 00 00 00 01]     <- tail 固定头
  +0x118..+0x11f ( 7B) [DYN  ] 动态/随机/密文/校验          <- 含尾部校验字节 x
  +0x11f..+0x120 ( 1B) [CONST] 固定值=[0d]                 <- tail 尾标 0x0D


```

一条命令把 288B 明文的 `prefix(9)` 与 `tail(15)` 边界完整切出来后，再对 `#3994487` 写入 `0x50006a2e` 的倒数第二个字节跑 `decompile --fold-rodata`：

```
$ runidbg-cli decompile x4.trace --addr 0x50006a2e --len 1 --from-seq 3990000 --at 3995280 --fold-rodata


```

```
uint8_t decompiled_slice(const uint8_t *in_0) {
    return (uint8_t)(in_0[0] ^ in_0[1] ^ in_0[2] ^ in_0[3] ^ in_0[4] ^ in_0[5] ^ in_0[6] ^ in_0[7]);
}



```

由此直接验证 `x = XOR(prefix[:8])`，288B 明文的头尾骨架完整定型：

```
prefix = EC ‖ rand[9](4B LE) ‖ 01 ‖ v0 ‖ v1 ‖ 18
tail   = (r8 >> 16)(2B LE) ‖ 40 00 00 00 01 06 1a 6a a8 a3 8c ‖ XOR(prefix[:8]) ‖ 0D


```

#### 4. 240B protobuf 中的四个时间派生字段与多时间戳纠偏

对经 ARX72 反解出的 240B protobuf `msg`，其中 4 个随时间戳变化的黑盒字段按数学结构逐一拆解：

*   **`f31`（GF(2) 仿射映射）**：先测 `f31(a) ^ f31(b) ^ f31(a^b) == f31(0)` 确认线性，再采 ≥31 组时间戳解 30 元线性方程组，得到 `f31_bit[i] = parity(t & MASK[i]) ^ CONST[i]`（`i = 0..29`）；
*   **`f34`（位重映射 + 4 条异或项）**：输入为 `rand_seq(t)[3]`，`out = 1 << 8` 叠加 30 条单比特搬运与 4 条异或项（`58 ← 5^20`、`59 ← 6^21`、`60 ← 7^22`、`61 ← 0^7^23`）；
*   **`f35`（分离快慢变量）**：输入 `rand_seq(t)[4]` 叠加 60 秒慢周期量 `f = (t // 60) & 0x1F`（写至 `(f << 46) | (f << 58)`），先在同分钟内固定慢变量解出主体映射，再跨分钟比对分离残留位；
*   **`f36`（复合中间量 + zigzag）**：先识别出 `rand[6] ‖ rand[7]` 经清 3 位与 5 位自校验置换得到的中间量 `x25`，再叠加时间商 `q = t * 1000 // 60000` 并统一 zigzag：
    
    ```
    init = ((r[6] << 32) | r[7]) & ~((1<<11) | (1<<43) | (1<<55))
    bits = ((init >> 17) ^ ((0x6124FEE993BC0001 & 0xFFFFFFFF) >> 13)) & 0x1F
    x25  = (init & ~0x7C00000) | (bits << 22)
    
    
    ```
    
*   **5 时间戳差异位锁定 3 个固定常量**：初版推导在 5 个不同时间戳（`…565 / …566 / …567 / …600 / …700`）下，`真实值 ^ 复算值` 的差异位恒定不变（`f34: [12,13,61,62]`、`f35: [39,59]`、`f36: [25,26,61,62]`）。差异位与时间无关说明骨架无误、只缺固定常量掩码，补上 `_F34_FIX = 0x6000000000003000`、`_F35_FIX = 0x0800008000000000`、`_F36_FIX = 0x6000000006000000` 后匹配率从 `0/15` 一步跳到 **`15/15`**。
*   **极少数时间戳下的 16B 分块退位边界（`f3` varint 缩为 4 字节）**：扩大时间戳批量核验时还会碰到一个隐蔽边界。大多数时间戳下，`f3` 经 zigzag 编码后 `>= 2^28`，varint 占 5 字节，此时序列化头部 `0x08 ‖ varint(f1, 5B) ‖ 0x10 0x02 ‖ 0x18 ‖ varint(f3, 5B) ‖ 0x22 0x04` 长度刚好为 `1+5+2+1+5+2 = 16` 字节，首块 `seed16` 恰好结束在 `aid` 之前，后续 240B `msg` 看起来像从 `aid` 独立起算；但当极少数时间戳让 `f3` 高 4 位全零（varint 缩为 **4 字节**）时，头部只剩 **15 字节**，整条连续 protobuf 按固定 16 字节切入 ARX72 时，`aid` 首字节（`'1'`）会被卷进首块 `seed16[15]`，后续主体内容必须整体前移一位（`content = content[1:]`）并多补 1 字节 PKCS#7 填充。这个边界也从侧面印证了 `seed16` 与 240B `msg` 本来就是同一条 256B 连续 protobuf 流：

![](https://bbs.kanxue.com/upload/attach/202612/939147_5PEV7JRDVFXGRAU.png)  
_图 10：X-Argus 常规与极少数时间戳下 f3 varint 16B 分块退位对照_

> **排错记录（采样跨度导致的跨调用状态误判）**：在排查同进程连续两次调用的差异时，曾误以为 ARX 状态跨调用链式传递；回头复核每块轨迹采样步长后才发现，每块实际包含 73 次轮写记录而非 72 次，先前采样把块内连续几轮当成了跨调用状态。真正导致两次调用不同的来源是 IV 种子后 8 字节（protobuf 内的 `f3` varint）。定位复杂状态机差异时，先核对写历史间隔再下结论，能省去不少弯路。

#### 5. 离线轨迹样本核验代码（只读验真）

对应 2.5 节的离线验算脚本，下面是对 `libmetasec_ov.so` 轨迹 `x4.trace` 五个核心片段（Simon-128 单步递推、`X-Gorgon` 后置位变换、`X-Ladon` VM 第 34 轮 Speck-128、`X-Argus` `K/IV` 拆半派生与 288B 尾部校验字节）的只读 Python 核验代码，全部断言与轨迹实测值逐位一致：

```
import hashlib

ror64 = lambda v, r: ((v >> r) | (v << (64 - r))) & ((1 << 64) - 1)


def verify_simon_prng_step():
    s0 = int.from_bytes(bytes.fromhex("e00111907f24fe85"), "little")
    s1 = int.from_bytes(bytes.fromhex("174ce1b990ca0da8"), "little")
    s3 = int.from_bytes(bytes.fromhex("e07ded9a4ab30932"), "little")
    bit = (0x3dc94c3a046d678b >> 0) & 1
    mask = 0xfffffffffffffffc | bit
    t = s1 ^ ror64(s3, 3)
    s3_next = (s0 ^ mask ^ t) ^ ror64(t, 1)
    assert s3_next == 0x036b5905700c6c63


def verify_gorgon_post_transform():
    b0, b1 = 0x6b, 0x0c
    t0 = b1 ^ (((b0 >> 4) | (b0 << 4)) & 0xff)
    t1 = ((t0 << 1) & 0xaa) | ((t0 >> 1) & 0x55)
    t2 = ((t1 << 2) & 0xcc) | ((t1 >> 2) & 0x33)
    out = (((t2 >> 4) & 0x0f) | ((t2 << 4) & 0xf0)) ^ 0xeb
    assert out == 0xb6


def verify_ladon_vm_round():
    r4 = int.from_bytes(bytes.fromhex("82fdc9a9caedb9a6"), "little")
    r6 = int.from_bytes(bytes.fromhex("58df34c6d7f4fc91"), "little")
    k  = int.from_bytes(bytes.fromhex("d2279f29a0267c0c"), "little")
    r6_next = (((ror64(r6, 8) + r4) & ((1 << 64) - 1)) ^ k)
    r4_next = r6_next ^ ror64(r4, 0x3d)
    assert r4_next == 0xc6f8a24ae640f9a6


def verify_argus_kiv_and_tail():
    p = bytes.fromhex("c02f250f86cc4f198d5706398d292a8b74169aba61affe7cba02e4a3b5198163")
    assert hashlib.md5(p[:16]).hexdigest() == "8252970d959b06db102e17d85c0ec1af"
    assert hashlib.md5(p[16:]).hexdigest() == "4d207ea37a419f7d622f81c6a2f53594"
    x = 0
    for b in bytes.fromhex("ec3d018d7c011002"):
        x ^= b
    assert x == 0x32

verify_simon_prng_step()
verify_gorgon_post_transform()
verify_ladon_vm_round()
verify_argus_kiv_and_tail()


```

与 `liboecsec_ov.so` 借 `0xdeadbeef` 离线反扫 `.rodata` 的思路一致，摸清 `libmetasec_ov.so` 的动态特征后，同样可以用十几行脚本按机器码指纹批扫整个 1.39 MB 的 `.text` 段（`+0x321d0..+0x186470`），快速掌握单次签名轨迹之外的全库保护分布：

```
import struct

buf = open("libmetasec_ov.so", "rb").read()
text = buf[0x321d0 : 0x321d0 + 0x1542a0]
svcs, br15, rors = [], [], []
for off in range(0, len(text), 4):
    (w,) = struct.unpack_from("<I", text, off)
    if w == 0xd4000001: svcs.append(0x321d0 + off)             
    if w == 0xd61f01e0: br15.append(0x321d0 + off)             
    if (w & 0x7fe0fc00) == 0x13800000: rors.append(0x321d0 + off)
print(f"svc={len(svcs)} br_x15={len(br15)} extr_ror={len(rors)}")



```

#### 1. 由机器码指纹拼出的全库静态保护面

*   **189 处内联 `SVC #0` 分布**：`0xd4000001` 从 `JNI_OnLoad` 紧邻位置（`+0x4f280`、`+0x4f71c`、`+0x4f780`）一直延续到端侧采集分支（`cmd_id = 0x02000002` 单次触发 7 次内联系统调用），绕过 libc 封装直接做进程与环境探测；
*   **148 处分布式 `br X15` 与 0 条原生 `ROR/EXTR`**：分布式派发点集中在 `+0x53edc..+0x5e***`，全段原生循环右移指令数为 0，解释了为何依赖旋转的 Speck-128 与 ARX72 全部落入自定义 VM（`op=63`）与移位组合中，静态按旋转指令搜特征会完全扑空；
*   **148 项 `.init_array` 与单入口命令路由**：所有业务能力在库加载阶段注入全局分发结构，运行时统一收敛在 `+0x120be0`，与 `liboecsec_ov.so` 的 `172 项 .init_array + Cronet 回调` 构成互补的两种工程组织模式。

#### 2. 四头整链对照验证收口

将 3.2~3.5 节由轨迹与多时间戳差分推导出的逻辑串联复算，与 `runidbg 0.6.0` 驱动的真实 `libmetasec_ov.so` 输出逐位对照，并在未参与建模的外推时间戳（`T0 + 17`）下继续复核：

<table><thead><tr><th>签名头</th><th>核心推导机制</th><th>核验范围</th><th>逐位对照结果</th></tr></thead><tbody><tr><td><code>X-Khronos</code></td><td>十进制时间戳裸值（<code>+0x9c320</code>）</td><td>多组时间戳</td><td>全量一致</td></tr><tr><td><code>X-Gorgon</code></td><td>缺回写变体 RC4（<code>+0x9a774</code>）+ 后置位反转 <code>F(b) ^ 0xEB</code></td><td>11 组向量 + 9 组交叉验证</td><td>逐字节一致</td></tr><tr><td><code>X-Ladon</code></td><td><code>rand[10]</code> + MD5 ASCII 68 项表 + VM 2×34 轮 Speck-128</td><td>多组实测向量</td><td>逐字节一致</td></tr><tr><td><code>X-Argus</code></td><td><code>K/IV</code> 拆半 MD5 + SM3 + ARX72 VM + 288B <code>batch-diff</code> + 4 时间字段</td><td>15/15 时间点 + <code>T0+17</code> 外推点</td><td>2B 头与 288B 明文全等</td></tr></tbody></table>

把拆解 `liboecsec_ov.so` 与 `libmetasec_ov.so` 两份样本时反复生效的排查顺序和 `runidbg 0.6.0` 命令组合抽离出来，整理为四套通用流程，遇到类似高混淆 ARM64 样本可直接套用：

面对几十万到数百万条混淆指令，按控制流逐行通读容易迷失在平坦化和花指令里，通常改从数据流切入：

*   **后向污点（查输出从哪来）**：
    1.  先从日志、抓包或 `strings` 里找到输出缓冲区地址，执行 `runidbg-cli search trace.rtrace --addr <out> --only-writes` 定位最后写入的 `end_seq`，同时排除堆复用残留（如 `liboecsec_ov.so` 里的 `"33"` 尾字节）；
    2.  结合 `calltree` 框定外层函数区间 `start_seq..end_seq`；
    3.  跑 `runidbg-cli taint trace.rtrace --mode backward --addr <out> --len <N> --from-seq <start_seq> --at <end_seq>`，剥离无关控制流，顺着有效数据依赖往回查源头（如 `liboecsec_ov.so` 追出 `X28` 动态 `xor_mask` 与 `HLE rand()`，`libmetasec_ov.so` 直接拉出 `aid="1233"` 字节序反转链）。
*   **前向污点（查输入去了哪）**：
    1.  已知输入或密钥位置时（例如 URL、`liboecsec_ov.so` 的 `"e073aff8ef05a232"` 或 `libmetasec_ov.so` 的固定密钥缓冲），先用 `search --ascii` 或 `search --bytes` 找到它进入内存的 `start_seq`；
    2.  跑 `runidbg-cli taint trace.rtrace --mode forward --addr <in> --len <N> --at <start_seq>`，追踪这块缓冲区依次经过了哪些拷贝、变换函数与最终落点。

碰到定制字节码虚拟机，没必要一开始就对着静态代码逐个分析所有 Handler，按顺序试下面几步更省精力：

![](https://bbs.kanxue.com/upload/attach/202612/939147_9VJTPYK7KPW7WB5.png)  
_图 11：通用 VMP 处理流程（先试穿透，再做结构提升）_

1.  **切小窗口**：先用 `calltree --min-insns 200` 圈出单次 VM 调用或单轮写回的 `start_seq..end_seq`，避免把外围 PLT 间接跳转混进候选调度点。
2.  **先试污点穿透**：直接对 VM 输出地址跑 `runidbg-cli decompile --addr <out> --len <N> --from-seq <start> --at <end> --fold-rodata`（多样本时补上 `--verify-trace <ref.rtrace>` 防动态变量误折叠）。无论是 `liboecsec_ov.so` 里的 4 组 8B CRC32 掩码，还是 `libmetasec_ov.so` 里的 34 轮 Speck-128 单轮迭代，确定性字节运算都能跳过虚拟 PC 和加密派发直接还原出位精确算式。
3.  **穿不过去或需完整建档时再做结构提升**：先用 `runidbg-cli vm --seq-range <start>..<end> --merge-by-bcmem` 合并共享同一 `bc_mem` 的分布式派发器并获取自动推荐的 `--base-reg`（如 `liboecsec_ov.so` 的 `X19`、`libmetasec_ov.so` 的 `X25`）；再 `dump` 派发指令核对操作码位域与跳转表解密偏移；最后带上 `--base-reg` 和 `--layout` 打印虚拟寄存器轨迹，并顺着 VM-Exit 哨兵位置定位外部原生函数调用（如 `+0xfdcbc` 调 CRC32、`+0x9cae4` 调 Simon-128 轮扩展）。

商业 SO 里的加密大多是标准算法拼上魔改细节或前后置变换，一般分四步核对：

![](https://bbs.kanxue.com/upload/attach/202612/939147_GVJGGTM5Z6YNFR2.png)  
_图 12：通用密码学算法差分与魔改排查流程_

1.  **扫特征窗口**：先跑 `runidbg-cli crypto-scan trace.rtrace`（脚本批处理可加 `--json`）拿候选算法（SHA-256、MD5、SM3、Simon-128、AES、RC4、CRC32 查表）的起止 `seq` 和读写地址，并可用 `search --pc <mod>+0xoffset` + `regs --at <seq>` 直接读函数入口参数寄存器；
2.  **拍边界内存并做多请求差分**：在窗口入口和出口用 `runidbg-cli mem --addr <buf> --len <N> --at <seq> --hexdump` 导出原始字节，用 `search --only-writes` 检查前后置变换与原位改写。连录多条请求后用 `runidbg-cli batch-diff` 按 `CONST/MONO/ENUM/DYN` 自动分段：在 `liboecsec_ov.so` 里它能立刻区分 `seq` 自增和动态 `xor_mask`，在 `libmetasec_ov.so` 里它能一次切出 `X-Argus` 288B 明文的头尾骨架，多时间戳差异位恒定时还能直接锁出缺失常量掩码；
3.  **魔改算法切单轮**：遇到未命中的自定义分组或魔改流加密，先定位状态数组反复覆写的序号，只框住一轮迭代跑 `dump` 或 `decompile --fold-rodata` 看骨架（如 `X-Gorgon` 两条 `strb w10` 暴露的缺回写 RC4、`Simon-128` 单步 PRNG 递推）；
4.  **独立脚本跨样本验真**：每还原一步，立刻拿多条轨迹的真实数据写只读脚本逐位验算，全量一致后再推进下一步。

遇到进程异常退出、入口噪音过大或离线仿真卡死时，按四类逐项排查：

1.  **先做入口降噪与分诊**：单入口多命令分发库（如 `libmetasec_ov.so` 的 `+0x120be0`）先用 `filter` + `unique_reg` + `probe` 热切换挡掉高频初始化调用，离线再按 `triage` 的算法集合区分初始化、端侧采集与签名路径；
2.  **查内联 `SVC #0` 与代码自校验**：用 `dump --seq-range` 看自动内联翻译出的 `[SVC] SYS_*` 调用名、路径参数与返回值，同时回溯进入前对 `.text` 段的 `MEM_READ`（如 `liboecsec_ov.so` `+0x11e530` 对 `+0x11e74c` 11 条指令的哈希校验，以及 `libmetasec_ov.so` `cmd_id=0x02000002` 的 7 次内联系统调用）；
3.  **查信号与非局部跳转**：看 `funcs` 里有没有 `sigaction`、`sigprocmask`、`tgkill`、`sigsetjmp`，并静态核对信号处理器内部改写了哪些全局状态字（如 `+0xd0aec` 写 `0x4bd`）。离线仿真不好模拟时，优先切真机 `runidbg-zygisk` 录制；
4.  **查环境探测与耗时遥测**：扫 `strings` 和 PLT 交叉引用，核对 `/proc/self/exe`（重点看 `e_machine` 架构检测）、`/proc/<pid>/task`、`prctl(PR_SET_PTRACER)`、`ptrace(PTRACE_GETREGSET, NT_ARM_HW_WATCH)` 以及 `si_ts` 等耗时上报字段；对耗时敏感的高频函数，真机录制时优先切 QBDI 后端降低执行开销。

先后拆完 `liboecsec_ov.so` 和 `libmetasec_ov.so` 两套风控库，前后花的时间比预想中少很多，实战里遇到的每个卡点也反过来推动了 `runidbg 0.6.0` 的迭代，有两点感受很深。

第一是 AI（Gemini Neon High，Ultra x20）接入真实执行轨迹后的实用程度确实超出预期。以前分析这类样本，最耗精力的是在几十万甚至数百万条指令、多个线程轨迹、静态 ELF 和内存快照之间反复切换对照，稍不留神就会被花指令、`"33"` 堆复用残留、第 64 字节凑巧算成 `0x00`，或者 ARX 块内采样跨度错位这类细节带偏。现在把 `runidbg` 产出的 `.rtrace`、密码学窗口、污点切片和反编译结果交给 AI，它可以自己顺着线索挑区间、核对两级或分布式 VMP 位域、定位缺回写 RC4 这类细微魔改、做多请求 `batch-diff` 并写 Python 逐位验算每一步变换，遇到可疑字节还会主动翻写历史核对。AI 替代不了逆向基础，但把繁琐的串联、试错和交叉验证接过去之后，人的精力可以集中在关键判断上。

第二是对定制化逆向工具的直观感受。过去大家习惯围着几款通用大型 GUI 工具转，自研仿真器、真机双后端追踪器或者离线污点反编译器门槛太高，维护成本也很重，个人或小团队很难持续投入。现在结合 AI 写代码、写回归测试，把针对自己日常场景的命令行工具、Trace 格式和分析流程整理下来，成本已经低了很多。遇到新类型的混淆、信号劫持或者 VMP，随时可以补进自己的工具链里，下次碰到类似样本就能直接复用。往后看，轻量、可脚本化、方便人机协同的专用逆向工具大概会越来越常见。

工具源码放在 [https://github.com/tiwe0/runidbg](https://bbs.kanxue.com/elink@b3dK9s2c8@1M7s2y4Q4x3@1q4Q4x3V1k6Q4x3V1k6Y4K9i4c8Z5N6h3u0Q4x3X3g2U0L8$3#2Q4x3V1k6@1K9i4N6W2x3q4)9J5c8Y4u0#2L8X3W2V1j5X3M7%60.)，文中涉及的 `runidbg-zygisk` 和离线 `vm`/`taint`/`decompile` 功能都已开源，欢迎有兴趣的朋友交流指正。

[传递专业知识、拓宽行业人脉——看雪讲师团队等你加入！！](https://bbs.kanxue.com/thread-275828.htm)

最后于 2 小时前 被 Ivory0 编辑 ，原因： 修复标题