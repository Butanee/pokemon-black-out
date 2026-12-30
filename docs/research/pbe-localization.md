# PBE 多语言边界静态研究（Godot 4.8 C# / .NET 10）

研究基线：PokemonEngine `feat/b359-godot-battle-modes`（`f9d13805`），只读静态核对；游戏仓库 `pokemon-black-out` 当前 `origin/main` 只有工程壳、AGENTS 与 issue 文档，没有运行时代码可对照。本文不假定项目已支持哪些语言，只记录 PBE 当前静态契约与缺口。

## 1. 语言列表与运行时能力

- 规范语言固定四种：`zh-Hans`、`zh-Hant`、`ja`、`en`（`src/PBE.Data/Localization/LanguageTags.cs:7`）。旧码仅精确别名：`zh-CN→zh-Hans`、`zh-TW→zh-Hant`（同文件 `:10`）；未知标签返回 false，不做拼写猜测或简繁转换（`:18`）。
- `source` 是数据原文标记，不是第五种译文（`docs/adr/0002-text-language-and-diagnostics.md`；`SqliteCatalog.SourceLocale`（`src/PBE.Data/SqliteCatalog.cs:28`））。
- UI 词典由 `PBE.Data` 嵌入四份 JSON（各 357 key），`Localizer` 在静态加载时校验四份 key 集合、key 数量与命名占位符集合一致（`Localizer.cs:92` 起）。占位符语法为 `{name}`（`:11`）。
- CLI 默认界面语言 `zh-Hans`（`src/PBE.Cli/Options.cs:12`）；Tools 默认 `en`（`src/PBE.Tools/Program.cs:55` 起）；Godot 面板默认 `zh-Hans`，可由 `PBE_PANEL_LOCALE` 覆盖，非法值回退首个规范语言并记诊断（`samples/godot/debug_panel_locale.gd:6`；`samples/godot/debug_panel.gd:16`）。
- 没有调用 Godot 原生 `TranslationServer`/`.po`/`.csv` 翻译管线；界面经 SDK 门面调用自定义 `Localizer`（`samples/godot/debug_panel_i18n.gd:1`）。
- 字体：面板按 locale 读取本机 `/System/Library/Fonts` 候选并逐字验证覆盖（`samples/godot/debug_panel_ui.gd:8`、`:196`）。不打包字体，候选路径为 macOS 专属，其他平台回退未验证（`docs/PBE兼容报告.md:25`）。

## 2. Localizer 精确键、回退与占位符

- 入口 `Localizer.ForLanguage(tag, onMissingKey)`（`Localizer.cs:27`）：空值取 `en`；未知 locale 抛 `LocalizationException("unsupported_language")`。
- `Get(key)`（`:36`）：当前语言精确命中即返回；缺失回退 `en` 并记录 `localization_missing_key` 诊断；`en` 仍缺返回稳定 key 本身并记录诊断，不伪装成译文。
- `Format(key, args)`（`:47`）：先取模板再替换命名占位符；缺参数抛 `missing_placeholder`；插入值不再二次展开。`Get` 不抛异常，`Format` 才会因缺参数失败。
- SDK `localize(locale, key, args)`（`SdkLocalization.cs:29`）：要求 locale/key/args 类型合法，返回 `{ok, value, error, locale, requestedLocale, key, fallback, missing, diagnostics}`；不要求先开库。`missing` 表示连 `en` 都没有而显示 key；`fallback` 表示缺当前语言但回退成功。`localize_error(locale, error)`（`:74`）对错误信封查 `sdk.error.<code>`（`:15`），未知 code 改用 `sdk.error.unknown`（`:18`、`:102`），保留原 `code/field/message` 并给出本地化 `text`；缺参数/未知语言返回 `invalid_argument`/`unsupported_language`。
- 错误码与诊断边界：SDK 错误信封的 `code/field/message` 为稳定英文开发诊断，不翻译；用户可见文案走 `localize`/`localize_error`（`docs/godot-sdk.md` 的既有契约；`SdkLocalization.cs`）。面板 `error_text` 将 `value.text` 显示在错误区，原始 JSON 留技术区（`samples/godot/debug_panel_i18n.gd:18`；`render_error` `:43`）。

## 3. 数据文本与 lookup

- 存储：SQLite `texts(kind,key16,language,name,description,formName)`，主键 `(language,key16)`；实体 `payload` 不含展示语言（`src/PBE.Data/SqliteCatalog.cs:327` 建表）。
- 文本包：`CatalogTexts` 提供 `pbe-texts-1` 的 `Import`/`Export`/`Missing`（`CatalogTexts.cs:30`、`:47`、`:151`、`:171`）。`language` 不能为 `source`（`SqliteCatalog.ResolveTranslationLanguage`（`src/PBE.Data/SqliteCatalog.cs:174`）），只接受规范码或别名；整包事务、重复 key/未知 key/kind 冲突/非法标签/错误版本/缺字段类型整批失败回滚（`CatalogTexts.cs:47` 起、`ParsePackage` `:88` 起）。导入是整行替换所列实体字段，未列实体和既有译文保留。重导目录时旧附加译文按 key 保留，悬空引用或 kind 冲突会中止回滚（`src/PBE.Data/SqliteCatalog.cs:62` 起、`ReadExtraTexts` `:132`）。
- 展示回退：`SqliteCatalog.TextByKey`（`src/PBE.Data/SqliteCatalog.cs:536`）解析规范码，经 `SelectStoredLanguage`（`:182`）优先规范行，只有旧别名行时读取旧行，不批量改名；`TextRow`（`:546`）逐字段取当前语言非空值，否则回退 `source`，仍缺为 null；`NameSource/DescriptionSource/FormNameSource` 报实际来源。`source` 无译文行或空字段不冒充已译。
- `missing-texts`（`CatalogTexts.cs:171`）：按目标语言原始行分类 `translated/fallback/not_applicable`，不回退后统计；未导入语言全部适用字段为 fallback。仓库无授权四语言实体译文包，当前真实库只有 `source` 行，缺译会如实报告（`docs/godot-sdk.md:323`、`docs/PBE数据工具.md:53`）。
- SDK `lookup(kind,idOrKey,form,lang)`（`SdkCatalogLookup.cs:18`）：按稳定 key/ID/唯一名称找实体并返回 `name/description/formName/textSource/entity`；`name` 缺失退化为 legacyId，描述为空。目标语言必须已安装（`:43` 只检查 `catalog.Languages` 是否含原样 `lang`，否则 `catalog_lang_unknown`）。**静态缺口**：文档称旧别名 `zh-CN` 映射到已安装 `zh-Hans` 行可读（`docs/godot-sdk.md:67`、`:321`；`docs/specs/b358-game-integration.md:88`），但 `samples/godot/addons/pbe_sdk/SdkCatalogLookup.cs:43` 在调用会做别名解析的 `TextByKey` 之前先按原样标签检查安装列表，旧别名输入会被提前拒绝；`source` 始终放行。

## 4. 战斗事件、合法动作、终局：稳定 ID 还是翻译文本

- Core 事件契约 `BattleEvent`（`src/PBE.Core/Contracts.cs:50`）只有 `Seq/TurnIndex/Type/Side/TeamIndex/.../MoveId/Value/Reason/Mechanic/RequestId/Cost/Count/.../Result/FromForm/ToForm/Slot/TargetSlot`，全部是稳定代码/数值/ID，没有已翻译句子。`BattleAction`（`:43`）与 `ActionRequest.LegalActions`（`:46`）同样只含 `Kind/Slot/MoveSlot/TargetSide/TeamIndex/Mechanic/TargetSlot/ReplacementTeamIndex` 等稳定字段。
- `BattleSettlement`（`Contracts.cs:84`）与 `BattleView` 的 `EndCause`、`Status`、`MechanicLock`、`WinnerSide` 都是稳定代码/ID；实体只带 `Id`/`Species` 等 ID；`BattleEngine.cs` 未读取 `Name`/`ShowdownName`/`FormName` 一类展示名，规则判定使用 ID。数据层的 Showdown 队伍导入导出才使用 `ShowdownName` 与实体展示名（`src/PBE.Data/ShowdownTeam.cs:72` 附近）。
- CLI 非 JSON 输出时仅把事件 `Type` 当 Localizer key 拼前缀（`src/PBE.Cli/Program.cs:175` 起），其余仍是原始 JSON；`--json` 机器字段不随 locale 变化。静态比对 `BattleEngine.cs` 的 `Emit(...)` 47 种事件类型，均在 `en.json` 有同名键；未命中时只会显示稳定 key 并记诊断。
- Godot 面板 `event_line`（`samples/godot/debug_panel_format.gd:135`）只把 `type/reason/result/moveId` 等原值填入 `panel.event.line` 模板，不把事件语义翻成自然语言；`action_label`（`:125`）仅对 `move` 使用模板，其余显示 kind+原始 JSON；`format_view`（`:87`）显示 species/status/item/ability ID 与 `panel.view.*` 模板，不查实体译文。`format_settlement`、`format_lookup`（`:164`）同理：lookup 结果带 `textSource` 并提示缺译字段。
- 因此事件/动作/终局本身是可本地化渲染的稳定 ID，**不存在**可供游戏直接展示的已翻译战报文本；游戏侧若想显示招式名、特性名、状态名或自然语言战报，必须自行把稳定 ID 映射到词典/数据译文或新增渲染层。

## 5. Mod / 导入语言支持与限制

- 没有 Mod 加载器或插件加载器：`src/PBE.Data/README.md` 明确「不新增……插件加载器」；`docs/PBE项目计划书.md:36`、`:263` 将 Mod 桥接列为当前范围外（暂缓）。
- 语言集合在编译期固定：`LanguageTags.Supported` 与嵌入资源 `PBE.Data.Localization.{lang}.json` 决定 `Localizer` 可用语言，新增 locale 需新增嵌入 JSON、通过 key/占位符一致性校验、补字体覆盖验证并重新构建；运行时无法只靠外部文件注册新 UI 语言。
- 数据语言只能通过 `import-texts`/`CatalogTexts` 或 `SqliteCatalog.AddText` 写入既有实体，且 `ResolveTranslationLanguage` 仅放行四种规范码或其别名；`source` 不可作为译文写入。旧库中历史自由标签行在重导时按 `IsValidLanguageTag` 保留并可被 `catalog.Languages` 读到，但 `TextByKey` 的 `ResolveLanguage` 仍只认四种规范码/别名，旧自由标签在查询时会报 `catalog_lang_unknown`；SDK `lookup` 同样先卡安装列表。即：数据库可残留旧标签，不代表运行时支持任意语言。
- 文本导入是 CLI/文件包离线流程，游戏内没有 mod 目录扫描、热加载或语言包发现机制；离线单机定位下可以外挂导入，但需要游戏侧自行调用工具或提供导入 UI。

## 6. UI 与错误提示怎样接

- 面板 UI 全部静态标签、按钮、占位符、状态与错误经 `debug_panel.gd:90` 的 `_l()` → `debug_panel_i18n.gd` → SDK `localize/localize_error`；切换语言只刷新展示，不调用业务 SDK、不改 `DataVersion`/状态哈希/快照/结算（`samples/godot/debug_panel_i18n.gd:88` 起；`samples/godot/debug_panel_locale.gd:35` 起）。面板 `LOCALES` 固定四项（`samples/godot/debug_panel.gd:16`）。
- 用户可见错误：面板 `render_error` 用 `localize_error` 输出 `panel.error.with_action` + 本地化 `value.text`；技术诊断区保留原始 `code/field/message` 与缺键/回退诊断（`samples/godot/debug_panel_i18n.gd:18`、`:43`、`:58`）。SDK 其它接口失败返回 `{ok:false,error:{code,field,message}}`，不抛异常作为控制流（`docs/godot-sdk.md` 的通用信封说明）。
- CLI/Tools 人类可读摘要、用法、错误前缀走同一 `Localizer`；`code/field/status/ID/协议字段` 保持原值（`docs/engineering/localization.md`；`src/PBE.Tools/Program.cs:34` 起、`src/PBE.Cli/Program.cs:14` 起）。

## 7. 多语言架构问题与游戏侧尚未解决项

1. 游戏壳尚未接入：`pokemon-black-out` 当前 `origin/main` 只有 `project.godot`、AGENTS 与 issue 文档，没有运行时代码、场景或本地化资源；无法静态确认游戏将如何选择 locale、加载 SDK、消费 Localizer 或展示战报。
2. 两套回退不能混用：UI 缺键回退 `en`→稳定 key，数据展示缺字段回退 `source`→空；游戏需分别处理 `localize` 的 `fallback/missing` 与 `lookup` 的 `textSource`，不能把 `source` 当译文或把 UI 回退当数据已译。
3. 战报/动作/终局只有稳定 ID：Core 事件、合法动作、结算、视图都没有展示文本。游戏需自行决定事件类型/原因/结果、招式名、特性名、状态名、道具名的词典键或数据查询路径；PBE 词典只含 46 个 `sdk.error.*`、事件短标签和面板模板，不覆盖完整战报句子，也不含实体四语言译文包。
4. 实体译文缺失：仓库无授权四语言实体译文，`missing-texts` 会报 fallback；`lookup` 未安装语言直接 `catalog_lang_unknown`。游戏不能假定四语言实体名可用。
5. `lookup` 别名缺口：旧 `zh-CN`/`zh-TW` 在 `Localizer` 和 `TextByKey` 可归一，但 `SdkCatalogLookup.cs:43` 的安装列表检查先于归一，别名输入可能被拒；需修复或在游戏侧统一先转规范码。
6. 字体未随包：面板依赖 macOS 本机字体路径，其他平台/缺字体未验证；新增语言还需验证实际字形覆盖。
7. 无 Mod/运行时语言扩展：新增 UI 语言需重新构建 PBE.Data 嵌入词典；实体译文只能离线导入且限于四种规范码（旧自由标签仅限遗留库且查询受限）。若产品需要数据 Mod 自带语言，当前没有加载契约。
8. 语言与确定性边界已隔离：locale 不进入 `DataVersion`/`ContentDigest`/状态哈希/快照/结算；游戏侧应保持只影响展示，不把本地化文本回写规则状态或存档。

## 8. 限制

- 仅静态阅读 PBE 源码、文档与样本；未构建、未运行 Godot，也未读取游戏运行时代码（仓库当前不存在）。
- 未核验真实窗口字体、平台 locale 探测、实体译文质量或跨平台导出。
