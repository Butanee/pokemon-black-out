# PokemonEngine 的低耦合对战适配边界

[Wayfinder #13](https://github.com/Butanee/pokemon-black-out/issues/13) · 2026-12-28（UTC+8）

**建议暂缓引入。** 目前没有可公开核验的源码版本或使用许可。项目先定义一场对战需要的输入、决策和结果。候选引擎通过验证后，最多承接战斗规则计算和单场状态机，项目保留流程和持久状态。

## 公开证据与未知项

本次匿名访问以下入口均返回 HTTP 404。链接是复核入口，响应可能随访问权限或时间变化。

| 一手来源 | 无法确认的事实 |
| --- | --- |
| [仓库](https://github.com/Butanee/PokemonEngine)、[元数据](https://api.github.com/repos/Butanee/PokemonEngine)、[源码及项目文件](https://api.github.com/repos/Butanee/PokemonEngine/contents) | 语言、运行目标、依赖、构建方式及对 Godot 的兼容性 |
| [README](https://api.github.com/repos/Butanee/PokemonEngine/readme)、[源码树入口](https://api.github.com/repos/Butanee/PokemonEngine/contents) | 公共入口、核心状态持有者、随机源能否注入、规则能否脱离场景运行，以及捕获、队伍、背包和存档的实际读写路径 |
| [提交](https://api.github.com/repos/Butanee/PokemonEngine/commits)、[标签](https://api.github.com/repos/Butanee/PokemonEngine/tags)、[发布](https://api.github.com/repos/Butanee/PokemonEngine/releases) | 可复核的提交 SHA、稳定源码路径和可用版本 |
| [许可](https://api.github.com/repos/Butanee/PokemonEngine/license) | 复制、修改、分发代码及附带数据的权利 |

404 只能说明本次无法公开读取，不能据此断言功能、版本或许可不存在。没有可引用的候选源码永久链接。

主项目基线为 [f1153486edacdef4d390d995b6a3fb1cad2e1d2f](https://github.com/Butanee/pokemon-black-out/commit/f1153486edacdef4d390d995b6a3fb1cad2e1d2f)。[project.godot](https://github.com/Butanee/pokemon-black-out/blob/f1153486edacdef4d390d995b6a3fb1cad2e1d2f/project.godot#L11-L15) 声明 Godot 4.8、C#、Mobile，[PokemonBlackOut.csproj](https://github.com/Butanee/pokemon-black-out/blob/f1153486edacdef4d390d995b6a3fb1cad2e1d2f/PokemonBlackOut.csproj#L1-L6) 使用 Godot.NET.Sdk/4.8.0 和 net10.0。这些配置只描述调用方。

## 推荐职责与复用范围

- **直接复用**。当前无已验证项。取得许可后，只有输入输出明确、无需场景或外部状态的计算函数可在适配器内部直接调用。
- **必须包裹**。引擎的会话、可变战斗对象、内容表、枚举、随机源和异常只在适配器内出现。若完整状态机依赖帧循环、全局随机数或直接写入玩家数据，优先只接可隔离的计算函数，由项目推进回合。
- **暂不复用**。任何未获授权的实现、资源和数据。即使授权明确，队伍所有权、背包、存档、场景和表现仍由项目负责。

## 拟议契约与生命周期

以下是项目侧设计建议，名称不代表上游已有 API。Godot 场景提交意图并播放事件。应用层控制会话，依赖项目定义的 `IBattleSession`。只有具体适配器引用候选库。领域层维护玩家数据和结算规则。

1. **创建**。应用层为每场对战生成 `battleId`。`Start(BattleSetup)` 接收双方出战快照、遭遇类型、规则版本、内容版本和种子，返回第一份 `BattleFrame`。快照使用项目的实例 ID、物种 ID、招式 ID、等级、HP、PP 和状态值。适配器按固定版本映射内容，未知 ID 明确报错，禁止用引擎枚举序号作为存档键。
2. **推进**。`Step(BattleCommand)` 接收场次、决策序号、行动者、动作和目标。`BattleFrame` 携带新序号、只读快照、合法选项、有序事件及可选终局结果。拒绝过期或非法指令时保持状态和随机序列不变。DTO 只含值和集合副本，不传 Node、Resource、引擎实例或玩家对象引用。动画耗时不影响计算。
3. **随机性**。应用层按场次提供可重放的随机源，记录算法版本、种子和指令。捕获和表现分别使用独立随机流。若上游不能控制全部战斗随机调用，不承诺确定性回放，也不接管整场状态。
4. **捕获**。项目校验遭遇类型、目标、道具和队伍或寄存容量，按决策序号预留道具。命令被接受后仅扣一次，拒绝则释放预留。项目依据战斗快照和内容规则判定捕获，成功时结束战斗并安排入队或寄存，失败时将耗费行动的结果交回状态机继续。若上游只提供已验证的概率公式，可在适配器内调用。
5. **结束**。应用层按场次和决策序号去重，将终局 HP、PP、状态及捕获结果一次性结算到领域对象，保存项目格式，释放会话。异常退出丢弃未提交变更，已确认的道具消费不得重复执行。初期只支持战斗外存档，不序列化引擎对象。

## 验证与替换

- 用固定返回值的假会话验证场景和应用流程。无 Godot 窗口运行同一组契约测试，覆盖非法指令、同种子重放、两场并行隔离、捕获失败续战、成功终止、重复结算和异常释放。
- 获得可公开核查的版本后，补上固定提交下的项目文件、入口、状态写入、随机调用、表现依赖和许可原文链接。核对代码与数据各自授权，构建并验证目标平台后再决定复用范围。
- 锁定引擎提交、映射表和规则版本。升级或替换时，用同一批快照和命令比较合法选项、事件顺序、终局差异与存档兼容性。确认预期差异后只为新场次切换适配器，保留旧版用于回退。

本次仅核查公开资料，未执行候选构建、对战或兼容性测试。
