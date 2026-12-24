# Godot 4.8 + .NET 10：macOS、Windows、Android 开发与导出条件核实

- 研究日期：2026-12-25
- 对应票据：[Butanee/pokemon-black-out#6](https://github.com/Butanee/pokemon-black-out/issues/6)（核实三端 C# 导出条件）
- 证据范围：Godot 4.8 stable 官方文档（`/en/4.8/`）、Godot 4.8 发布资产、Godot `4.8-stable` 源码；Microsoft .NET 10 官方支持矩阵与发布说明。
- 测试边界：本次只做官方资料与源码核实，**未运行任何构建、导出或真机测试**。下文“支持”只表示官方文档/源码给出支持路径，不等于实机已验收。

## 结论摘要

| 端 | 官方结论 | 开发侧最低条件（官方口径） | 目标框架 | 运行时分发 | 官方列出的导出架构 | 实验性/限制 |
| --- | --- | --- | --- | --- | --- | --- |
| macOS | 支持 | .NET 10 SDK（Arm64/x64）+ Godot 4.8 .NET 版编辑器（`mono_macos.arm64` / `mono_macos.x86_64`）；Godot 4.8 编辑器最低 macOS 11（Intel）/ macOS 13（Apple Silicon），但 .NET 10 官方支持 macOS 15/26/27 | `net10.0` | 默认随游戏打包 .NET 运行时（self-contained） | 官方模板导出 Universal 2 `.app`，含 x86_64 + ARM64 | 桌面 C# 支持无“实验性”标记；文档未列 C# 专属限制 |
| Windows | 支持 | .NET 10 SDK（x64/x86/Arm64）+ Godot 4.8 .NET 版编辑器（win64/win32/windows_arm64）；Visual Studio 2026（4.8 升级指南要求从 VS 2022 升级） | `net10.0` | 默认随游戏打包 .NET 运行时（self-contained） | x86_64（默认）、x86_32、arm64 | 桌面 C# 支持无“实验性”标记；文档未列 C# 专属限制 |
| Android | 实验性支持（自 4.2） | **只能在桌面编辑器开发**（Android 编辑器不支持 C#/Mono）；.NET 10 SDK + Godot 要求的 Android SDK/JDK；不需要在 Android 设备上装 .NET | `net10.0`（Android 条件也写 `net10.0`，不是 `net10.0-android`） | Godot 导出的 Android 模板包含 Mono 运行时；`UseMonoRuntime` 默认开启（除非 PublishAot） | 4.8 文档未列 C# ABI；Godot 导出器支持 armeabi-v7a / arm64-v8a / x86 / x86_64；.NET 10 平台支持表列 Arm32 / Arm64 / x64 | **experimental**；4.2–4.3 文档曾明确限制 arm64/x64 + .NET 7+，4.4 起文档删除该限制；4.8 未给出新的限制清单 |

补充：Web 平台 C# 不支持（Godot 4 全系），不在本次三端范围；iOS 也不在本次范围。

## 版本与证据基线

- **Godot 4.8 stable 已发布**：GitHub `4.8-stable` release 发布于 **2026-12-10T19:16:23Z**（[release](https://github.com/godotengine/godot/releases/tag/4.8-stable)），文档以 `https://docs.godotengine.org/en/4.8/` 提供。
- **Godot 4.8 的 .NET 10 硬要求**：
  - 4.8 RC3 发布公告：`.NET 10.0 or newer is required for this build, changing the minimal supported version from .NET 8 to 10.`（[RC 3](https://godotengine.org/article/release-candidate-godot-4-8-rc-3/)）
  - 4.8 升级指南：“The new minimum required .NET version is 10.0. This change will also require upgrading from Visual Studio 2022 to Visual Studio 2026 (GH-123738).”（[Upgrading from Godot 4.7 to Godot 4.8](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)）
  - 上游 PR [#123738](https://github.com/godotengine/godot/pull/123738)（`.NET: Upgrade packages and minimum TFM required to net10.0`，2026-09-26 合并）说明动机为 .NET EOL。
  - 源码常量 `GodotMinimumRequiredTfm => "net10.0"`（[ProjectGenerator.cs](https://github.com/godotengine/godot/blob/4.8-stable/modules/mono/editor/GodotTools/GodotTools.ProjectEditor/ProjectGenerator.cs)）。
- **.NET 10 基线**：LTS 版本，10.0.0 发布于 2025-11-11（[release notes](https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.0/10.0.0.md)）；官方支持 OS 表最后更新 2026-09-28、状态 Active（[supported-os.md](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)）。
- **4.8 发布页未突出 .NET 10**：4.8 亮点文章没有提到 .NET 10；该要求的主要证据来自升级指南、RC 公告、4.8 文档和上游源码。

## 通用条件（三端共用）

1. **必须使用 .NET 版 Godot 编辑器**：标准版不带 C#；`.NET` 版（发布资产名标记为 `mono`）才带 C#。4.8 发布资产同时包含标准版与 .NET 版编辑器、`.NET 导出模板`。（[C#/.NET 文档](https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/index.html)、[4.8 release assets](https://github.com/godotengine/godot/releases/tag/4.8-stable)）
2. **必须单独安装 .NET SDK**：Godot 只自带运行已编译游戏所需的 .NET 组件，不包含 MSBuild/C# 编译器；官方要求“Godot 4.8 requires .NET 10 or later”，且 64 位编辑器应配 64 位 SDK。（[C# basics](https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/c_sharp_basics.html)）
3. **目标框架为 `net10.0`**：4.8 生成的 `.csproj` 以 `net10.0` 为默认、最低 TFM；Android 条件块同样设 `net10.0`。当前仓库的 [PokemonBlackOut.csproj](../../PokemonBlackOut.csproj) 已是 `Godot.NET.Sdk/4.8.0` + `net10.0`，与官方生成结果一致（本次未执行 `dotnet build`）。
4. **导出模板需单独下载**：Godot 4.8 的 `Godot_v4.8-stable_mono_export_templates.tpz`；Android 另有 `godot-lib.4.8.stable.mono.template_release.aar`（约 101.7 MB）。证据：[4.8 release assets](https://github.com/godotengine/godot/releases/tag/4.8-stable)。
5. **桌面运行时默认自包含**：4.8 文档称 Godot 自带运行已编译游戏所需的 .NET 组件；上游 PR [#107569](https://github.com/godotengine/godot/pull/107569)（截至 2026-12-25 仍为 open）描述现行为“Bundling the entire .NET runtime with every game build”，拟增加关闭 self-contained 的选项。因此 4.8 桌面导出默认随游戏打包 .NET 运行时；**具体打包的 10.0.x 补丁版本文档未明示**。
6. **外部编辑器**：4.8 文档列出 Visual Studio 2026、VS Code、MonoDevelop、Visual Studio for Mac、Rider；升级指南明确从 VS 2022 需升级到 VS 2026。Visual Studio 的安装需勾选 `.NET desktop development` 工作负载。（[C# basics](https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/c_sharp_basics.html)、[升级指南](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)）

## macOS

### 开发
- **编辑器**：官方 4.8 发布资产提供 `Godot_v4.8-stable_mono_macos.arm64.zip` 与 `Godot_v4.8-stable_mono_macos.x86_64.zip`（[4.8 release](https://github.com/godotengine/godot/releases/tag/4.8-stable)）。
- **SDK**：.NET 10 SDK 提供 macOS x64 与 Arm64 安装包/压缩包（[.NET 10.0.0 downloads](https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.0/10.0.0.md)）。
- **系统版本**：Godot 4.8 编辑器最低 macOS 11（Intel，Compatibility）、macOS 12（Intel，Forward+/Mobile）、macOS 13（Apple Silicon）（[System requirements](https://docs.godotengine.org/en/4.8/about/system_requirements.html)）；但 .NET 10 支持矩阵只列 **macOS 15、26、27（Arm64 / x64）**（[supported-os.md](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)）。开发/运行 .NET 10 的 macOS 实际应按 **macOS 15+** 评估，Godot 文档的 macOS 11/13 下限不能直接套用于 .NET 10。
- **架构**：macOS 上 .NET 10 支持 Arm64 与 x64（同上）；Godot 4.8 系统要求为 x86_64 或 Apple Silicon ARM。

### 导出
- **官方模板产出一个 Universal 2 `.app`**：文档原文“macOS apps exported with the official export templates are exported as a single "Universal 2" binary `.app` bundle”，Universal 二进制同时支持 Intel x86_64 与 ARM64（Apple Silicon）（[Exporting for macOS](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_macos.html)）。
- **.NET 模板存在**：4.8 发布资产含 `Godot_v4.8-stable_mono_export_templates.tpz`（[release](https://github.com/godotengine/godot/releases/tag/4.8-stable)）。
- **注意事项**：官方文档指出从 Windows 导出的 `.app` 因文件系统限制缺少 `executable` 标志，不能直接在 macOS 运行；导出为 `.zip` 不受影响（同上）。这是通用导出限制，不是 C# 专属。
- **待验证**：官方文档没有明确声明 .NET 版 Universal 2 导出包内实际同时嵌入 x64 与 Arm64 两套 .NET 运行时，也没有给出 .NET 10 在 macOS 11–14 上的运行保证。

## Windows

### 开发
- **编辑器**：4.8 发布资产提供 `.NET` 编辑器 `mono_win64.zip`、`mono_win32.zip`、`mono_windows_arm64.zip`（[4.8 release](https://github.com/godotengine/godot/releases/tag/4.8-stable)）。
- **SDK**：.NET 10 SDK 提供 Windows x86、x64、Arm64（[.NET 10.0.0 downloads](https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.0/10.0.0.md)）。Godot 文档要求 64 位 SDK 配 64 位编辑器。
- **外部 IDE**：Visual Studio 2026（安装 `.NET desktop development`）；4.8 升级指南要求从 VS 2022 升级（[升级指南](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html)）。VS Code / Rider 仍列在支持编辑器中。
- **系统版本**：Godot 4.8 编辑器最低 Windows 10（[System requirements](https://docs.godotengine.org/en/4.8/about/system_requirements.html)）。但 .NET 10 支持表列出的 Windows 10 仅 **1607 (E)、1809 (E)、21H2 (E)、21H2 (IoT)**；Windows 11 列有 23H2 (E)、24H2、24H2 (E/IoT)、25H2、26H1；通用 Windows 10 22H2 不在表中（[supported-os.md](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)）。因此 .NET 10 开发/运行应以 **Windows 11** 或对应企业版/LTSC 为准，不能把 Godot 的“Windows 10”下限直接等同于 .NET 10 支持范围。

### 导出
- **官方列出的导出架构**：x86_64（默认）、x86_32、arm64（[Exporting for Windows](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_windows.html)）；.NET 10 本身支持 Windows 的 x64、x86、Arm64 三种架构（[supported-os.md](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)）。
- **.NET 模板存在**：`Godot_v4.8-stable_mono_export_templates.tpz`（[release](https://github.com/godotengine/godot/releases/tag/4.8-stable)）。
- **待验证**：官方 Windows 导出页没有区分标准版与 .NET 版的架构支持矩阵；.NET 版编辑器有 win32/arm64 构建，不等于导出模板已验证覆盖 x86_32/arm64 的 C# 导出。

## Android

### 开发
- **Android 编辑器不支持 C#/Mono**：4.8 文档“Limitations & known issues”明确列出“No C#/Mono support.”（[Using the Android editor](https://docs.godotengine.org/en/4.8/tutorials/editor/using_the_android_editor.html)）；4.8 发布资产中 Android 编辑器也只有标准版，没有 `.NET` 版。因此 C# 项目的 Android 开发与导出必须使用 **Windows/macOS/Linux 桌面编辑器**，不能在 Android 设备上直接开发 C#。
- **SDK/JDK（桌面编辑器手动配置）**：Godot 4.8 Android 文档要求 OpenJDK 17；Android SDK 通过 Android CLI 安装 `platform-tools`、`build-tools/36.1.0`、`platforms/android-36`、`cmdline-tools/latest`、`ndk/29.0.14206865`、`cmake/3.22.1`；更高 JDK 受支持但推荐 JDK 17（[Exporting for Android](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_android.html)）。
- **4.8 新增自动配置**：从 Godot 4.8 起，编辑器可从 Project → `Setup Android Build...` 或 Export Presets 提示自动下载安装 **Android 和 Java SDK**；文档未说明它覆盖 .NET SDK（因此 .NET 10 SDK 仍需自行安装）（同上）。
- **.NET 10 Android 平台支持**：Android 14、15、16、17；架构 Arm32、Arm64、x64；`API 21` 用作最低 SDK 目标（[supported-os.md](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)）。
- **JDK 组合需实测**：Godot 4.8 要求 JDK 17；Microsoft 的 .NET 10 说明称 Android 支持新增 JDK 21，且当前 Microsoft Learn 的 Android 依赖页已按更新的 .NET 版本推荐 JDK 21（[What's new in .NET MAUI for .NET 10](https://learn.microsoft.com/en-us/dotnet/maui/whats-new/dotnet-10)、[Install .NET for Android dependencies](https://learn.microsoft.com/en-us/dotnet/android/getting-started/installation/dependencies)）。两套官方文档没有给出“Godot 4.8 + .NET 10 + JDK 17/21”的组合验证声明。

### 导出与运行时
- **状态**：C# 自 Godot 4.2 起可导出 Android，但“support is experimental”（[Exporting for Android](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_android.html)）；C# 平台支持页写法相同：“Android support is currently experimental.”（[C#/.NET](https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/index.html)）
- **目标框架**：4.8 的 `ProjectGenerator.cs` 为 Android 条件块设置 `TargetFramework` = `net10.0`，并注释“Non-gradle builds require .NET 10 to match the jar libraries included in the export template.”（[ProjectGenerator.cs](https://github.com/godotengine/godot/blob/4.8-stable/modules/mono/editor/GodotTools/GodotTools.ProjectEditor/ProjectGenerator.cs)）
- **运行时**：4.8 的 `Godot.NET.Sdk` 在 `Android.props` 中，当未启用 `PublishAot` 时默认 `UseMonoRuntime=true`（[Android.props](https://github.com/godotengine/godot/blob/4.8-stable/modules/mono/editor/Godot.NET.Sdk/Godot.NET.Sdk/Sdk/Android.props)）。即默认走 Mono 运行时。
- **模板**：4.8 stable 资产含 `godot-lib.4.8.stable.mono.template_release.aar`（Android C# 导出库）与 `.NET` 导出模板包（[release](https://github.com/godotengine/godot/releases/tag/4.8-stable)）。
- **ABI**：Godot 4.8 的 Android 导出器列出四种 ABI：`armeabi-v7a`(arm32)、`arm64-v8a`(arm64)、`x86`(x86_32)、`x86_64`（[export_plugin.cpp L699-L706](https://github.com/godotengine/godot/blob/4.8-stable/platform/android/export/export_plugin.cpp#L699-L706)）；.NET 10 支持表中 Android 仅列 Arm32、Arm64、x64（没有 x86 32 位）（[supported-os.md](https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md)）。
- **Gradle/AAB**：4.8 文档说明上传 Google Play 的 AAB 需要通过 Gradle 构建并签名（[Exporting for Android](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_android.html)）；上游源码注释区分“non-gradle builds”，说明 Gradle 与非 Gradle 构建都存在，但**官方文档没有明确给出 C# + Gradle 构建的支持范围或验证结论**。

### Android 实验性限制与版本变化（关键）
- **4.2–4.3 的旧限制**：当时官方文档明确写明“Android 支持为实验性并有一些限制：Android 项目需以 .NET 7.0+ 为目标；只支持部分 Android 架构：`arm64` 和 `x64`”。例如 4.2 版文档（[C#/.NET 4.2](https://docs.godotengine.org/en/4.2/tutorials/scripting/c_sharp/)）。
- **4.4 起限制清单被移除**：godot-docs 提交 [62b342bb](https://github.com/godotengine/godot-docs/commit/62b342bb)（2024-09-19）标题为“C#: Update platform support for 4.4 and new minimum required TFM”，提交内容删除了“Only some Android architectures are supported: arm64 and x64”“Android 需 .NET 7.0+”等条目，并说明“Remove Android restrictions that no longer apply in 4.4”。
- **4.8 现状**：4.8 的 C# 平台支持段落只说“Android support is currently experimental.”，未再列出具体限制；C# basics 顶部仍写“Android and iOS platform support is available as of Godot 4.2, but is experimental and some limitations apply”，但链接指向的平台支持段落中没有具体限制清单。**不能据此推断“没有任何限制”**，只能确认旧版明确的两条限制已从 4.4 起移除。
- **4.5 的版本约束可作历史参照**：4.5 升级指南称“Android now requires targeting .NET 9 when exporting C# projects to Android, other platforms continue to use .NET 8 as the minimum”（[Upgrading from Godot 4.4 to Godot 4.5](https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.5.html)）。说明 Android 端的最低 .NET 版本历来高于桌面端，最终在 4.8 统一为 .NET 10。

## 文档无法证明、需实机/流水线验证的项

1. **三端真实构建与运行**：Godot 4.8 .NET 版 + .NET 10 SDK 下，项目能否成功构建、导出并启动；编辑器内构建、运行、调试是否正常。
2. **macOS**：
   - Universal 2 `.app` 中 .NET 运行时是否同时包含 x86_64 与 Arm64，且两架构都能运行。
   - 在 macOS 13/14 上（低于 .NET 10 支持表的 macOS 15）能否运行；在 macOS 15/26/27 上实机验证。
   - 从 Windows/Linux 交叉导出 macOS 包（`.app` 需补可执行位，或改用 `.zip`）在 C# 场景下的可用性。
3. **Windows**：
   - `x86_32` 与 `arm64` 的 C# 导出模板是否随 4.8 提供并可用（官方仅在通用导出页列架构，未给 C# 架构矩阵）。
   - 普通 Windows 10 22H2（非 E/IoT LTSC）上运行 .NET 10 游戏的兼容性；按 Microsoft 支持表这不在官方支持内。
4. **Android ABI**：4.8 的 C# 导出实际支持哪些 ABI（arm64-v8a / armeabi-v7a / x86_64 / x86）；.NET 10 支持 Arm32/Arm64/x64 而 Godot 导出器列出 x86；需逐 ABI 实测 APK 安装与启动。
5. **Android 设备/系统版本**：Android 14–17 实机（arm64，另含 x64 模拟器/设备）上 Mono 运行时加载、启动、退出与性能；历史上有过 `Failed to load hostfxr` 类问题（如已关闭 issue [#118854](https://github.com/godotengine/godot/issues/118854)），需要当前 4.8 组合实测。
6. **Android 构建链**：C# + Gradle build 是否可用；AAB 生成、签名、Google Play 目标 API 要求、Gradle 目录结构（4.8 升级指南称 `res://android/build` 结构变化）在 C# 下的表现。
7. **JDK 版本组合**：Godot 4.8 要求 JDK 17，而 .NET 10 新增 JDK 21 支持；用 JDK 17 与 JDK 21 分别构建验证。
8. **4.8 自动 Android/Java SDK 配置**：自动安装的组件版本（platform 36 / build-tools 36.1.0 / NDK 29 等）是否与手动要求完全一致；它与 C# 的 .NET SDK 是否互不干扰。
9. **运行时补丁版本**：导出包实际捆绑的 .NET 10.x 运行时补丁版本、是否包含完整共享框架、目标机器是否仍需额外安装运行时（self-contained 默认下的实际目录）。
10. **AOT/发布选项**：`PublishAot`、`UseMonoRuntime=false`、裁剪等组合在 Android 上是否可用；文档未给出 Godot 4.8 的支持承诺。
11. **调试与热重载**：三端外部编辑器调试、C# 热重载限制（4.8 文档列出的“State is currently not saved and restored when hot-reloading”等 gotchas 是否仍然适用）。
12. **签名/公证/商店要求**：macOS 签名/公证、Windows 代码签名、Android keystore 与 Play 提交流程均未在本次核实范围内验证。

## 资料缺口与表述注意

- **“some limitations apply”没有展开**：4.8 文档保留了“some limitations apply”的措辞，但平台支持段落未列 Android 具体限制；旧版限制在 4.4 文档提交中被删除。实际限制需从 4.8 行为测试或上游 issue 进一步确认。
- **4.8 C# basics 存在旧句**：页面结尾仍保留“As of Godot 4.0, exporting .NET projects is supported for desktop platforms (Linux, Windows and macOS). Other platforms will gain support in future 4.x releases.”，与页面顶部“Android/iOS 自 4.2 起实验性支持”不一致；以顶部说明与平台支持段落为准。
- **Microsoft Learn 页面会随版本更新**：本报告查阅时（2026-12-25）部分 Microsoft Learn Android 页面已按后续 .NET 版本更新默认值（例如 `net11.0-android` 示例、JDK 21 推荐）；本报告对 .NET 10 的 Android 架构/OS 结论主要取自 .NET 10 的 `supported-os.md` 与 .NET 10 发布说明。
- **.NET 10 支持表可能继续更新**：`supported-os.md` 标注最后更新 2026-09-28；后续补丁可能调整 Windows 版本或 macOS 版本列表，落盘到实现基线时应重新核对。
- **“支持”≠“已验证本机可用”**：上述均未执行实机构建/导出；在把该技术栈写入架构决策前，至少应完成一次三端最小 C# 项目的构建、导出和启动冒烟测试。

## 主要来源

- Godot 4.8 stable release：<https://github.com/godotengine/godot/releases/tag/4.8-stable>
- Godot 4.8 文档：
  - C# basics：<https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/c_sharp_basics.html>
  - C#/.NET（平台支持）：<https://docs.godotengine.org/en/4.8/tutorials/scripting/c_sharp/index.html>
  - Upgrading from Godot 4.7 to 4.8：<https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.8.html>
  - Upgrading from Godot 4.4 to 4.5：<https://docs.godotengine.org/en/4.8/tutorials/migrating/upgrading_to_godot_4.5.html>
  - System requirements：<https://docs.godotengine.org/en/4.8/about/system_requirements.html>
  - Exporting for Windows：<https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_windows.html>
  - Exporting for macOS：<https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_macos.html>
  - Exporting for Android：<https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_android.html>
  - Using the Android editor：<https://docs.godotengine.org/en/4.8/tutorials/editor/using_the_android_editor.html>
- Godot 上游源码/提交/PR：
  - `4.8-stable` ProjectGenerator.cs：<https://github.com/godotengine/godot/blob/4.8-stable/modules/mono/editor/GodotTools/GodotTools.ProjectEditor/ProjectGenerator.cs>
  - `4.8-stable` Android.props：<https://github.com/godotengine/godot/blob/4.8-stable/modules/mono/editor/Godot.NET.Sdk/Godot.NET.Sdk/Sdk/Android.props>
  - `4.8-stable` Android 导出器 ABI 列表：<https://github.com/godotengine/godot/blob/4.8-stable/platform/android/export/export_plugin.cpp#L699-L706>
  - PR #123738（.NET 10 / net10.0）：<https://github.com/godotengine/godot/pull/123738>
  - PR #107569（非 self-contained 发布，open）：<https://github.com/godotengine/godot/pull/107569>
  - godot-docs 提交 62b342bb（4.4 移除 Android 限制）：<https://github.com/godotengine/godot-docs/commit/62b342bb>
- Godot 4.8 RC 3 公告：<https://godotengine.org/article/release-candidate-godot-4-8-rc-3/>
- Microsoft .NET 10：
  - .NET 10.0.0 release notes：<https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.0/10.0.0.md>
  - .NET 10.0 supported OS：<https://github.com/dotnet/core/blob/main/release-notes/10.0/supported-os.md>
  - What's new in .NET MAUI for .NET 10（Android API 36/JDK 21 支持）：<https://learn.microsoft.com/en-us/dotnet/maui/whats-new/dotnet-10>
  - Install .NET for Android dependencies：<https://learn.microsoft.com/en-us/dotnet/android/getting-started/installation/dependencies>
