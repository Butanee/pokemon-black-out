# 离线 Mod 能改哪些战斗内容

2026-12-29 静态核对，补充[既有能力矩阵](https://github.com/Butanee/pokemon-black-out/blob/9e3767fb3d4d1d007c57a496961ad75cdde49009/docs/research/pbe-sdk-core-matrix.md)。PokemonEngine main（B358，`75688f38`）与 B359（`f9d13805`）的下列数据和计算逻辑一致。行号取 B359。D、T、Q 分别指 `src/PBE.Data/` 下的 `DataCatalog.cs`、`TeamValidator.cs`、`SqliteCatalog.cs`，E 指 `src/PBE.Core/BattleEngine.cs`。未运行游戏、导入样包或实测三端。

**结论**　可信内容可在构建目录时扩充属性、调整相克与六项种族值。SDK v1 开战前打开已导入的 SQLite 目录，没有直接合并玩家 JSON 包或注入效果的接口。离线导入仍需宿主实现。见 `docs/godot-sdk.md` 7–16、66、364–369，`samples/godot/PbeSdk.cs` 30–45，Q 62–81。

| 内容 | 准入与实际计算 |
|---|---|
| 新元素属性 | PBS 读取 `types` 及其下划线分片，招式、物种和形态须引用目录中的属性。SQLite 保存属性及引用，Core 通常从物种取出战属性。普通太晶仍限固定 18 种，星晶和物种强制属性另判。D 81–90、142–147、167–179、248、333、497，Q 235、257–271，T 70，E 395–400、3092–3103、3328–3332。 |
| 相克 | 按防守属性列出攻击属性。普通路径依次判免疫、弱点、抵抗、其余，倍率为 0、2、0.5、1，多属性相乘后进入伤害。新属性作为攻击方时还须改相关旧防守行。任意倍率没有对应字段，特殊招式和天气可改判。D 146–147，E 3107–3137、7189、8197。 |
| 能力值 | PBS 固定六项，每项 1–255，速度在第 4 位，导入时调序。等级 1–100，个体值 0–31，努力值单项 0–252、总计至多 510。Core 按六项、等级和性格等计算，新增第七项需改模型和公式。D 465–469，T 11、55–59，E 3330–3332、3422–3435。 |
| 特性、携带道具 | 可引用已支持 ID，特性还须属于该物种形态的普通或隐藏特性。Core 另查特性名单、道具类别与模式。例外和倍率实际按身份触发，复制名称不能赋予新 ID 同样效果。T 51–54，E 587–638、660–676、8199–8209、8295。 |
| 招式 | 普通单打部分新 ID 可复用现有函数。物理或特殊攻击须满足威力、命中、PP、目标和标志等条件。普通伤害、半吸血等通用分支要求附加概率为零，半吸血按函数分派。部分招式绑死 ID 和参数，多席另审。T 60–68，E 970–977、1416、1908–1911、2170–2172、2666–2675、2707、2746–2748、8626–8629，`MoveFunctionRuleDefinitions.cs` 129。 |
| 全新效果 | 需在 Core 实现并注册处理器，核对建战准入、补真实调用测试并重新构建宿主。仅加目录行无法定义新行为。E 629–638、2170–2172，`docs/godot-sdk.md` 364–369。 |

## Godot 4.8 的本地文件边界

- [数据路径](https://docs.godotengine.org/en/4.8/tutorials/io/data_paths.html)说明导出后 `user://` 可写。Windows 默认在 `%APPDATA%`、macOS 在用户的 Application Support 下，均使用 Godot 的项目子目录。Android 属移动端，目录为应用私有。不能假定玩家能直接投放文件。原生路径可用 `ProjectSettings.globalize_path()` 转换。
- 建议用 [FileAccess](https://docs.godotengine.org/en/4.8/classes/class_fileaccess.html) 读文本，[JSON.parse](https://docs.godotengine.org/en/4.8/classes/class_json.html) 检查解析结果，再校验大小、字段、范围、重复 ID 和交叉引用。拒绝不可信对象反序列化。三端导入入口及目录构建可行性待验证。
- 不可信包仅接收数据。[PCK](https://docs.godotengine.org/en/4.8/tutorials/export/exporting_pcks.html) 可带脚本且默认替换同路径资源，关闭替换仍保留脚本风险。[自定义资源](https://docs.godotengine.org/en/4.8/tutorials/scripting/resources.html)可在加载时引入脚本，因此不直接加载外来 PCK、场景或资源。
