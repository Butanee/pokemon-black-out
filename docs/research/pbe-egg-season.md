# PokemonEngine 蛋培育与季节数据边界

核查对象：PokemonEngine 本机 B359（`feat/b359-godot-battle-modes`，`f9d13805`）与 B358（`release/b358-merge-main`，`75688f38`）的 `docs`、`src/PBE.Core`、`src/PBE.Data`、`samples/godot` 与 PBS 数据。静态阅读，未构建、未运行、未改引擎。行号均取 B359；两版 `PBE.Core/Contracts.cs` 只有注释行差异，`PBE.Data` 除注释外无差异，SDK 的蛋/季节相关面也无差异。下文 `E` 指 `src/PBE.Core/BattleEngine.cs`。

## 结论速览

| 问题 | PokemonEngine 现状 | 归属 |
|---|---|---|
| 蛋个体、孵化步数、蛋状态 | 无蛋实体，无孵化状态/步数计数；`TeamMember` 无蛋字段 | 游戏需新增 |
| 亲代与性别、培育组、蛋群 | 成员有性别；目录只保留 `GenderRatio`；PBS 源里的 `EggGroups`、`HatchSteps`、`EggMoves` 未进模型 | 性别可由成员/目录提供，培育规则与蛋群数据需游戏补或扩数据层 |
| 遗传（招式/个体值/特性/球） | 无遗传实现；`TeamMember` 有 IV/招式/特性，无球字段 | 游戏需新增 |
| 亲代是否离队、接收者、孵化归属 | 无培育系统、无接收者/归属/交换/仓库 | 游戏需新增 |
| 仓库 | SDK 只有单队 `pbe-team-save-1`（1–6 名战斗成员）；无箱子/仓库/宠物池 | 游戏需新增 |
| 季节字段、季节变化入口、季相联动 | Core/Data/SDK 无季节/时间/日历/换季 API；四季鹿类仅作为普通形态数据存在 | 游戏需新增季节系统；引擎只提供形态数据 |

## 数据层已有事实

- **PBS 源存在培育字段，但导入模型只取一部分。** `pokemon-essentials/PBS/pokemon.txt` 每节有 `GenderRatio`、`GrowthRate`、`CatchRate`、`Happiness`、`EggMoves`、`EggGroups`、`HatchSteps`、`Color`、`Shape`、`Habitat` 等（示例行 5、6、9、10、15–17）；工作树 `pokemon.txt`+`pokemon_forms.txt` 中 `HatchSteps` 898 处、`EggGroups` 900 处、`EggMoves` 372 处、`GenderRatio` 898 处。
- `DataCatalog.cs:82` 只列读取基名 `pokemon_metrics/pokemon_forms/pokemon/moves/abilities/items/types`；物种构造成 `SpeciesData`（`Models.cs:37–48`，`DataCatalog.cs:240–244`）只读 `Types`、`BaseStats`、`GenderRatio`、`Abilities`、`HiddenAbilities`、`Weight`、`SOS`、`DefaultForm`、`Evolutions`、`TeraType`、`Happiness`。`EggGroups`、`HatchSteps`、`EggMoves`、`GrowthRate`、`CatchRate`、`Color`、`Shape`、`Habitat` 不进入 `SpeciesData`。`EggMoves` 仅在插件补丁合并逻辑中作为追加去重的键（`DataCatalog.cs:115–116`），不产出字段。
- 形态继承同样只补 `GenderRatio`、属性、能力、特性、体重等（`DataCatalog.cs:528–531`）；未见蛋字段继承。
- **成员模型没有蛋/培育/球相关字段。** `TeamMember`（`Models.cs:54–56`）只有昵称、物种、形态、性别、道具、特性、等级、性格、EV、IV、招式、闪光、亲密度、太晶属性、极巨等级、Gmax 因子；`Gender` 为 `Unspecified/Male/Female/Genderless`（`Models.cs:14`）。
- `TeamValidator.cs` 只做引用/范围/形态检查与固定性别约束（48–50 行），并声明不做习得合法性与赛制条款（5–7 行）；`Happiness` 0–255（69 行）。`ShowdownTeam.cs` 的导入/导出字段为能力、等级、亲密度、太晶、闪光、EV/IV、招式（70–98、165–180 行），明确拒绝 `Pokeball` 等字段（178–179 行）。SDK 完整 DTO 字段表同样不含蛋/球/培育（`SdkTeamCodec.cs:16–20`），默认值见 126–137 行，固定性别补全见 143–152 行。
- 道具目录可读到球类条目与 `PokeBall` 标记（`PBS/items.txt:3827,3836`），但 `ItemData`（`Models.cs:28–31`）只保留 Z/杂项/投掷/封印/自然之恩字段，不保留 `PokeBall`；成员也没有球字段，不能据此推出捕获或蛋的球继承。

## 蛋与孵化：无运行时

- 引擎文档明确“战斗外行为（野外、菜单、进化、培育等）尚无独立运行层，目前主要作为数据字段或准入边界存在”（`docs/PBE实现进度.md:73`），兼容报告同口径并列入捕获（`docs/PBE兼容报告.md:33`）。覆盖账本直言“本引擎没有蛋的概念”（`docs/archive/coverage/PBE单打覆盖-特性道具分诊.md:735`）。
- 代码检索 Core/Data/SDK 未见 `egg`/`hatch`/`breed`/`daycare`/`incubator` 等实现（`EggMoves` 仅上述合并键）；无蛋物品、孵化器、培育屋、步数计数、接收者、交换、亲代离队或孵化生成为成员的动作。
- 存在最小对战外规则骨架，但未提供培育：`OutOfBattleTrigger` 只有 `AfterBattle/UseItem/UseMove/MapEnter/LevelUp/Interact`（`OutOfBattleContext.cs:4–12`），上下文只有触发、物种、特性、道具、地图 ID（18–23 行），接口为纯函数 `IOutOfBattleRule.Use`（`IOutOfBattleRule.cs:4–7`），结果只有 `Applied/Code/Message`（`OutOfBattleResult.cs:4–9`）。规则定义有 OutOfBattle 槽位（`MoveRule.cs:12`、`AbilityRule.cs:9`、`ItemRule.cs:9`），但检索未见实现；无蛋/培育触发，也没有队伍、仓库、接收者或持久化变更的返回。
- **SDK 只有战斗队伍存档，不是仓库系统。** `pbe-team-save-1` 是单文件单队：`{schema,dataVersion,teamId,members:[{memberId,member,condition}],appliedSettlements}`（`SdkTeamDocuments.cs:47–64`），成员 1–6，行含 `TeamMember` 与 HP/PP/状态/状态计数条件（21–32 行）；校验见 `SdkTeamDocumentRules.cs:84–98`。`SdkTeamStore` 的 Save/Load/Apply（`SdkTeamStore.cs:64–85,189–307`）只对单队原子写和结算写回，写回只改形态、等级、道具与 HP/PP/状态（257–264、281–307 行）；无箱子、仓库、发送/接收、亲代换队或孵化归属。
- 公开 SDK 面（`PbeSdk.cs:136–456`、`sdk.gd:109–341`）为建战、视图/事件/提交、快照、结算、队伍存取/关联、本地模式与本地化；`lookup` 仅支持 species/move/ability/item/type/nature（`SdkCatalogLookup.cs:20–29`），返回原始实体与文本（47–52 行）。没有培育、蛋操作或仓库接口。

## 季节：无状态与入口

- 在 Core、Data、SDK 的 `.cs/.gd/.json/.tscn` 中检索 `season/Season/SEASON/季节/季相/TimeOfDay/Calendar/SetSeason` 均为 0 命中；`PBS/metadata.txt` 也无季节键。`BattleSetup`（`Contracts.cs:6–9`）无季节或地图天气参数；`FieldState` 只有战斗内 `Weather`（`ID:TURNS`）与 `Terrain`（`Contracts.cs:529–534`）。
- 战斗天气只由场内招式/特性设置并倒计时（`docs/PBE核心API.md:79–83`），该文档明确“未实现…天气对招式命中与形态变化的影响”；未见季节→天气、季节→遭遇、季节→进化或季节→形态切换入口。
- **季相形态仅作为普通形态数据存在。** `PBS/pokemon.txt` 的 DEERLING 基础形态有季节类目/图鉴文案（15166–15191 行，15189 行 `FormName = 春天的样子`）；`SAWSBUCK` 基础形态同理（15193 起）；`PBS/pokemon_forms.txt:1396–1415` 声明二者 1–3 号形态为 Summer/Autumn/Winter Form，分别按普通形态导入（`DataCatalog.cs:528–531`）。`TeamValidator.IsMechanicForm` 只拒绝战斗专用/Mega/Gmax 形态（`TeamValidator.cs:27–31`），因此这些形态在目录中可选为普通成员，但引擎没有按季节自动切换形态的逻辑；游戏若要做季相联动，必须自行维护季节状态并切换形态/表现。

## 游戏需补的系统

1. **蛋实体与持久化**：蛋的物种/形态、IV、性格、特性、招式、球、剩余孵化步数、亲代快照、接收者/归属、蛋状态与孵化倒计时；这些字段不在 `TeamMember`、`pbe-team-save-1` 或 Core 状态中。
2. **培育与遗传规则**：亲代筛选、培育组/蛋群匹配、亲代性别与道具影响、蛋种决定、招式/IV/特性/球的遗传与随机判定；引擎没有相关规则，PBS 的 `EggGroups/HatchSteps/EggMoves` 也未被导入，游戏需自带数据或扩展 `PBE.Data`（属引擎改动）。
3. **接收者、仓库与归属**：领取蛋、寄存亲代（含离队）、孵化后进入队伍/仓库、交换或发送给接收者；现有 SDK 只支持固定 1–6 人战斗队伍的存档与写回，没有箱子/仓库/收发模型。
4. **季节系统**：季节/时间字段与推进、季节变化事件、地图/遭遇/形态/表现联动；引擎没有季节状态或接口，只有战斗内天气与静态季相形态数据。

## 未验证与边界

- 仅静态核查上述两工作树与文档，未运行测试或构建；“无某接口”基于源码、SDK 与文档检索，未穷尽外部插件或未检出分支。
- 未把 Showdown/ESS 上游的培育规则当作 PBE 能力；PBE 数据目录只是静态 PBS/Showdown 导入结果。
