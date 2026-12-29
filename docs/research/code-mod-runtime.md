# 离线单人代码 Mod 的运行时边界

2026-12-30 静态核对，补充[数据包研究 #17](https://github.com/Butanee/pokemon-black-out/issues/17)。目标为 Godot 4.8 C#、.NET 10。未构建、导出、真机测试或提交商店审核。

**建议优先验证 WAMR 经典解释器，只收经校验的 Wasm 模块。** 它有三端构建说明和 C 层预算接口，但 Android 支持等级低。若无法可靠计量，改评 wasmi。原生 Lua 5.4 留作备选，排除进程内第三方 .NET 程序集。Windows、macOS、Android 全部验收后同步开放，任何一端未通过都维持全端关闭。

## 运行时取舍

- **WAMR**　[安全说明](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/doc/security_need_to_know.md)把 Wasm 当不可信输入，把 AOT 产物当可信输入。仅启用解释器和边界检查，禁用 AOT、JIT、WASI、内置 libc、线程、共享内存，拒绝所有导入。使用独立线性内存传值。[构建选项](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/doc/build_wamr.md)及[嵌入接口](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/doc/embed_wamr.md)。
- **限额**　[WAMR API](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/core/iwasm/include/wasm_export.h#L1945-L1956) 的指令限额默认 -1，须为执行环境设正预算。用[实例参数](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/core/iwasm/include/wasm_export.h#L750-L790)限制最大页数与栈，预检初始页、表和模块大小。按[内存模型](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/doc/memory_tune.md)，应用堆、运行时全局堆、操作数栈及可能单独映射的线性内存需分别核算。未证实选定构建启用计量或覆盖实例化期间的执行，先拒绝 start 段，并验证自动初始化入口。
- **三端证据**　[平台表](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/README.md#supported-architectures-and-platforms)列 Windows、macOS、Android，[Android 构建](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/product-mini/README.md#android)可生成 arm64-v8a 等 ABI 的共享库。[支持分级](https://github.com/wasm-micro-runtime/wasm-micro-runtime/blob/e2666d712d07d3a156f040659eb1751d7f3f0ba6/doc/tiered_support.md)中经典解释器属 A，Darwin 兼容性属 B，Windows 和 Android 兼容性属 C。具体目标另分级，Windows x64 MSVC 属 B，Android x64 属 C，未确认 Android ARM64 等级。上游安全说明对维护者强调 Tier A，不能假定三端享有同等安全维护。
- **wasmi**　[配置](https://github.com/wasmi-labs/wasmi/blob/85a3fe8cd9cf374ef7e22e79ba8f818c576568ed/crates/wasmi/src/engine/config.rs#L383)启用 fuel，[Store](https://github.com/wasmi-labs/wasmi/blob/85a3fe8cd9cf374ef7e22e79ba8f818c576568ed/crates/wasmi/src/store/mod.rs#L200)设预算，[ResourceLimiter](https://github.com/wasmi-labs/wasmi/blob/85a3fe8cd9cf374ef7e22e79ba8f818c576568ed/crates/core/src/limiter.rs#L46)控制内存和表增长。沿用零导入和私有内存。已有[C 接口构建说明](https://github.com/wasmi-labs/wasmi/blob/85a3fe8cd9cf374ef7e22e79ba8f818c576568ed/crates/c_api/README.md)，未证实该接口完整暴露 Rust 限额、Android ABI 或三端 Godot 绑定，可能需要自建可信 Rust 桥。
- **原生 Lua 5.4**　每包独立 [lua_newstate](https://www.lua.org/manual/5.4/manual.html#lua_newstate)，[分配器](https://www.lua.org/manual/5.4/manual.html#lua_Alloc)跟踪并拒绝超额分配。[只加载文本](https://www.lua.org/manual/5.4/manual.html#pdf-load)，恶意字节码可使解释器崩溃。用独立 [_ENV](https://www.lua.org/manual/5.4/manual.html#2.2) 和最小函数白名单，禁用文件、系统、包、调试、动态加载、协程和脚本侧保护调用，不传原生指针或对象。[计数钩子](https://www.lua.org/manual/5.4/manual.html#lua_sethook)只统计 Lua 函数指令，无法限制解析或耗时 C 调用。宿主用[受保护调用](https://www.lua.org/manual/5.4/manual.html#4.4)处理错误，防止 panic 终止进程。[C 库的可移植性](https://www.lua.org/manual/5.4/manual.html#1)仅支持评估三端移植，未验证三端构建及绑定。
- **进程内 .NET**　[AssemblyLoadContext](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.loader.assemblyloadcontext?view=net-10.0)中的代码拥有进程全部权限。[卸载依赖插件配合](https://learn.microsoft.com/en-us/dotnet/standard/assembly/unloadability)，[现代 .NET 缺少 CAS 和新建 AppDomain](https://learn.microsoft.com/en-us/dotnet/core/porting/net-framework-tech-unavailable)。三端均无法借此禁止文件、网络、宿主内存访问或强制逐包停机和限内存，未验证 Android 动态加载。

## 宿主约束与放行条件（建议）

1. 默认禁用。逐包展示来源、内容摘要与请求权限，用户明确授权后才实例化。内容或权限变化需重新授权，可随时撤销。只传最小只读快照的副本，客体改副本不影响原件。禁止文件、网络、系统 API、宿主地址及跨包共享。
2. 仅接收有长度和数量上限的请求。宿主先检查偏移、长度、格式和授权，Core 按当前回合、身份、合法目标、数值和剩余资源复核整批，再统一提交。越界、超额、异常或拒绝均丢弃整批并销毁实例。解释器和桥仍与宿主同进程，须审计并跟进安全修复。
3. 三端签名发行包分别验证原生库加载、拒绝未授权包及越权访问、初始化与运行死循环、递归、内存及表增长、畸形输入、越界输出、失败后存档不变和下一回合可用。单独测加载时间、宿主复制开销及进程峰值，指令数不保证时限。预算数值待测。

## Android 分发

- [Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/index.html)支持 Windows、macOS，Android C# 仍属实验性。按[导出说明](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_android.html)验证签名 AAB 及实际安装包，检查[原生库 64 位配对](https://developer.android.com/google/play/requirements/64-bit)和[16 KB 页对齐与运行](https://developer.android.com/guide/practices/page-sizes)。
- [Google Play 政策](https://support.google.com/googleplay/android-developer/answer/16559646?hl=en)限制从 Play 外下载 dex、JAR、原生库等可执行代码，对经虚拟机或解释器间接访问 Android API 的代码有例外，运行时加载的解释语言也不得允许违规行为。未确认本地 Wasm 或 Lua Mod 可过审。解释器随包交付，只由用户离线导入，按[Android 安全建议](https://developer.android.com/privacy-and-security/risks/dynamic-code-loading?hl=en)复制到应用私有存储并在加载前复验完整性。摘要只能识别内容变化，不能证明安全。
