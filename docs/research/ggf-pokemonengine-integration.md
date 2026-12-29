# GodotGameFramework 底座与 PokemonEngine 宿主集成核实

- 研究日期：2026-12-28
- 对应票据：[Wayfinder #14](https://github.com/Butanee/pokemon-black-out/issues/14)
- 证据范围：上游 Git 引用、源码和文档，本仓 `origin/main` 的 `f115348`，本机获准读取的 PokemonEngine B358/B359 工作树文档（B359 `f9d13805`）及项目声明。仅静态核查；B359 的本地三模式尚未在本作环境构建或运行验证。

## 结论摘要

采用 GGF 管理启动、流程、事件和表现层生命周期，保留本仓 Godot 4.8 + net10.0。首轮建议以 `Empty` 固定提交为导入基线，按本作重建场景装配，保留 GGF 的注册、更新和关闭机制。PokemonEngine 只在可信宿主内裁决战斗。两个项目的版本声明能对齐，GGF 仍须迁移验证。

## 版本与证据基线

- [上游](https://github.com/nuoyanruoshui/GodotGameFramework) 的 HEAD 指向 [main 5865620d7c579feb56d8bf5263354698e8ba739a](https://github.com/nuoyanruoshui/GodotGameFramework/tree/5865620d7c579feb56d8bf5263354698e8ba739a)。另有 Empty、test，查询时未见标签。[README][说明] 推荐纯框架用户采用 [Empty b08cd71edc908b6451b99e1833bf49d3782c6241](https://github.com/nuoyanruoshui/GodotGameFramework/tree/b08cd71edc908b6451b99e1833bf49d3782c6241)。
- 两份快照的 [main 项目][项目]、[Empty 项目](https://github.com/nuoyanruoshui/GodotGameFramework/blob/b08cd71edc908b6451b99e1833bf49d3782c6241/Godot/GodotProject/GodotProject.csproj) 均为 Godot.NET.Sdk 4.7.0、net8.0。对 Framework 目录做 Git 差异比较，Empty 仅多出 [StringExtension.cs](https://github.com/nuoyanruoshui/GodotGameFramework/blob/b08cd71edc908b6451b99e1833bf49d3782c6241/Godot/GodotProject/Framework/GodotGameFrameworkCore/Utility/StringExtension.cs) 和对应 UID。[Empty 场景](https://github.com/nuoyanruoshui/GodotGameFramework/blob/b08cd71edc908b6451b99e1833bf49d3782c6241/Godot/GodotProject/Framework/GameFramework.tscn#L1-L48) 仍引用 TheGame，不能直接删掉示例目录。
- 本仓 [项目](../../PokemonBlackOut.csproj#L1-L6) 和 [引擎设置](../../project.godot#L14-L28) 为 4.8.0、net10.0、Mobile。上游 [设置][启动] 为 4.7、Forward Plus。保留本作程序集名和渲染设置，复查上游 [unsafe、手写 AssemblyInfo、日志符号及 Newtonsoft.Json 13.0.4][项目] 的实际用途，避免整体覆盖项目。

## 模块复用与替换

| 范围 | 证据与接入决策 |
| --- | --- |
| 核心与桥接 | [设计分层][分层] 为 GameFramework 管理器与 GodotGameFrameworkCore 节点桥接。实际核心内 [路径工具][路径] 调用 ProjectSettings，[流程基类][日志] 调用 GodotGameFramework.Log。先在 Godot 宿主内保留两层，独立无引擎程序集须先替换这些调用。 |
| 注册与驱动 | 复用 [GameEntry、GF 缓存、按优先级更新及逆序关闭][生命周期]。核对 [主场景及 Autoload][启动] 和 [UpdateDriver UID][驱动]，测试重进场景无重复轮询、旧节点引用。 |
| FSM 与 Procedure | [模块解析][模块] 依赖 GameFramework 命名空间、去掉接口名首字母与反射构造，任意接口实现不会自动替换。保留管理器，按 [ProcedureComponent][流程] 的 FSM 和类型名装配本作流程。替换 [示例入口、更新、预载、游戏流程和分组资源][场景]。 |
| 事件与 UI | 复用事件、对象池，按需接 UI。其 [组件][界面] 依赖事件、资源和对象池，可按类型名换表单 Helper。缓存命中可能同步完成，先注册等待者。按 [池化规则][事件] 复制必要字段再转发，禁止保存已归还的事件对象。 |
| 资源与业务 | [资源常量][资源] 固定 TheGame 目录，迁移前逐项重定向。实体、声音、场景管理可按表现需求引入。示例分组和数据表不接管战斗权威数据。[NetworkComponent][待办] 仍列待实现，不能假定框架已有联机授权。 |

## PokemonEngine 边界

本机证据均相对获准的 B358/B359 工作树。只列定位与结论，不附本机路径、私有实现或数据。

- `samples/godot/PbeGodot.csproj:1–9` 使用 4.8.0 / net10.0，引用 Core。`src/PBE.Core/PBE.Core.csproj:1–3` 使用 net10.0，声明 IsAotCompatible，引用 Data。`src/PBE.Data/PBE.Data.csproj:1–13` 使用 net10.0，嵌入本地化 JSON。该声明不能证明整条依赖链已通过 AOT 或导出。
- `docs/godot-sdk.md`（B359 工作树 `f9d13805`）显示 SDK v1 仍为 **host-only**，不是联网多人接口。旧 `setup()`/`setup_from_showdown()` 仍创建普通 ESS 单打；新增纯单机固定布局 `setup_local()`/`setup_local_from_showdown()` 已覆盖：`doubles`（普通 ESS 两席：1 真人控制己方两席，敌方两席由 AI 驱动）、`horde`（1 真人 vs 5 AI 群战，敌方恰 5 只且无替补）、`raid`（1 真人 + 3 AI 队友 vs AI Boss 的单机四席 Raid，轮限可配 1–1000，默认 10）。公开仓库 `main` 尚未包含 B359；当前能力来自本机 B359 工作树文档，未在本作环境实测。网络多人、真人混合 Raid、任意 controllers/玩家数/AI 开关、Mega/Z/Tera/Dynamax 或能量通用编排、SOS、自定义能力/道具/招式仍未覆盖；本地 Raid 不声称官方完整 Raid 条款。旧原生样例与有限 SDK 的能力须分开评估。认证与传输由游戏负责。
- 建议由本作宿主适配器独占 SQLite、引擎会话、快照、恢复和结算。单机可同进程；本地三模式下公开 `requests()`/`view()`/`submit()` 只接受 `player-1`，AI 请求由宿主内部驱动，完整权威事件、快照、记录和结算仍由可信宿主保密。若将来扩展联机，再由宿主校验身份、席位与请求有效性后提交指令，按观察者生成可见视图和事件 DTO；客户端只发选择，拒绝直接暴露 SDK 提交入口或完整快照。
- GGF 流程接收自有 DTO 并驱动 UI，业务侧不传 Node、GF 静态引用、池对象或 PBE 内部类型。退出时释放订阅、关闭会话。恢复后验证重复结算不会二次写回。

## 测试门禁与更新策略

1. 上游 [开发说明][构建] 列出构建命令并说明未检测到测试框架。main 树仅见一个 csproj，未见 GitHub Actions 工作流。没有证据表明存在强制 CI。迁移后建议先跑 Debug、Release 构建及 Godot 无头启动，再验证流程切换、池化事件、UI 缓存命中、退出重启。
2. B359 `docs/godot-sdk.md` 列出本地三模式的测试记录及 `bash scripts/check-godot-sdk.sh`、`bash scripts/check-godot-sdk-export.sh` 门禁，后者覆盖 macOS 干净目录与 SQLite 缺失失败。建议在授权环境复跑，再对本作 macOS、Windows、Android 导出包验证类型反射、资源加载、数据库定位和单场战斗闭环。
3. 建议记录上游 SHA、导入范围和本作补丁。升级独立提交，逐次比较框架、场景 UID、项目依赖和许可，门禁失败回退到上一固定版。保留 [根 MIT][许可] 的 NuoYan 及 [子项目许可][子许可] 的 GGF Contributors、Jiang Yin 声明与许可全文。第三方插件、素材和 PokemonEngine 分发权另核；B359 文档声明了本地三模式测试记录，但在本作环境或公开发行版采用前仍须对目标平台和模式复验。
4. 框架升级与运行时更新分开处理。[资源审计][热更] 记录 SHA256 校验、备份回退及部分包加载后无法即时卸载的限制。[程序集热更][设计] 属 Windows / Android 设计文档，首轮保留随应用发版，未核实可用前不启用远程代码更新。

## 未验证项

本轮未执行构建、测试、导出或联网对战。4.8 API 与源生成器兼容、裁剪后反射、移动端渲染、SQLite 部署及宿主隔离仍需实测。B359 多打能力为文档核查，未在本作环境实测；未确认上游分支保护、发布承诺或私有流水线。

## 主要来源

上游引用均固定到核查提交。另见 [框架文档目录](https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/docs/README.md)。

[说明]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/README.md#L51
[分层]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/README.md#L89-L112
[项目]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/GodotProject.csproj
[启动]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/project.godot#L14-L33
[场景]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GameFramework.tscn#L1-L48
[路径]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GameFramework/Utility/Utility.Path.cs#L10-L49
[日志]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GameFramework/Procedure/ProcedureBase.cs#L9-L68
[模块]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GameFramework/Base/GameFrameworkEntry.cs#L52-L105
[生命周期]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/docs/FrameworkCore.md#L33-L154
[流程]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GodotGameFrameworkCore/Procedure/ProcedureComponent.cs#L52-L129
[界面]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GodotGameFrameworkCore/UI/UIComponent.cs#L150-L193
[资源]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GodotGameFrameworkCore/Config/GameFolderConstant.cs#L11-L16
[事件]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/README.md#L649-L660
[待办]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/README.md#L667-L671
[构建]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/CLAUDE.md#L12-L17
[热更]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/docs/ResourceHotUpdateAudit.md#L125-L141
[设计]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/docs/CodeHotUpdateDesign.md
[许可]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/LICENSE
[子许可]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/LICENSE
[驱动]: https://github.com/nuoyanruoshui/GodotGameFramework/blob/5865620d7c579feb56d8bf5263354698e8ba739a/Godot/GodotProject/Framework/GodotGameFrameworkCore/SingletonSystem/UpdateDriver.cs.uid
