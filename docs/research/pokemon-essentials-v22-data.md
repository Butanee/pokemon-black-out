# Pokémon Essentials v22 数据与状态归属（面向 Godot C# 离线单人怪物收集 RPG）

研究日期：2026-12-27。对象：用户指定的 **Pokémon Essentials v22**。

- 来源：官方仓库 [Maruno17/pokemon-essentials](https://github.com/Maruno17/pokemon-essentials)（`master` 默认分支），tag [`v22`](https://github.com/Maruno17/pokemon-essentials/releases/tag/v22)，commit `44bb2d253f4129f9fe57c39555d38f83b8e74863`（2026-11-21，"Updating to v22"）。
- Release 说明链接到官方 wiki 的 [Change log/v22](https://essentialsengine.miraheze.org/wiki/Change_log/v22)（已抓取确认 HTTP 200）。
- 下文所有文件路径与行号均按该 tag 的源码；未逐个核对 wiki 的 API 页面，属于**未验证**部分。
- 已核实：tag 存在、源码内容（本地 sparse clone 到 `/tmp/pe22`）、release 与 changelog 页面可访问。

## 1. 结论速览（给 Godot C# 的借鉴）

1. **静态数据与个体实例彻底分离**：`GameData::Species`（含 Form）、`GameData::Item`、`GameData::BagPocket`、`GameData::Metadata`、`GameData::PlayerMetadata` 是由 PBS 编译出的只读注册表，按 Symbol id 查；`Pokemon` 是个体，持有全部持久字段。
2. **Species/Form 是一张表里的多个键**：形态不是嵌套对象，而是 `SPECIES`（form 0）和 `SPECIES_form`（form N）并列存进同一 `DATA` 哈希；查找时先试 `SPECIES_form`，没有则回落到基础 `SPECIES`（`008_Species.rb:157-166`）。
3. **个体持有「来源」快照**：`Pokemon` 在构造时把 `owner` 拷成 `Pokemon::Owner(id, name, gender, language)`，并记录 `obtain_method/obtain_map/obtain_level/hatched_map/personalID` 等；`stats` 是派生值（`calc_stats`），不构成独立持久数据（`001_Pokemon.rb:1147-1170, 1209-1277`）。
4. **队伍唯一归属 Trainer**：`Trainer#party` 是 `Array`，上限 `Settings::MAX_PARTY_SIZE = 6`（`001_Trainer.rb:11-15, 110-112`；`001_Settings.rb:258`）。`PokemonStorage#party` 只是委托 `$player.party`，`party=` 显式抛 `ArgumentError`（`004_PokemonStorage.rb:122-133`）。
5. **存储独立于 Trainer**：`PokemonStorage` 有 40 个 Box（`NUM_STORAGE_BOXES = 40`），每 Box 6×5=30 格；`$PokemonStorage` 是全局存档对象（`004_PokemonStorage.rb:4-56, 58-70`；`001_Settings.rb:260`）。
6. **容量溢出规则**：获得/捕获时若 `party` 未满先进 party，满则 `pbStoreCaught` 进当前 Box 的第一个空位、再找任意 Box，全满返回 `-1`；`pbBoxesFull? = party_full? && storage.full?` 是「没地方放」的总闸（`004_PokemonStorage.rb:233-254`；`002_Utilities_Pokemon.rb:4-6, 17-33`）。
7. **球在「选择指令时」预扣，失败/未使用再还回**：`pbRegisterItem` 调 `pbConsumeItemInBag` 从 `$bag` 扣掉，`pbReturnUnusedItemToBag` / `pbCancelChoice` 负责归还（`006_Battle_ActionUseItem.rb:33-76`；`009_Battle_CommandPhase.rb:17-27`）。
8. **捕获成功只改个体并入暂存，图鉴/盒子/计数在战斗结束统一提交**：`pbThrowPokeBallSuccess` 把 `pkmn` 推进 `@caughtPokemon`；`pbEndOfBattle` 调 `pbRecordAndStoreCaughtPokemon` 逐只 `pbSetCaught`→图鉴→`pbStorePokemon`→`@caughtPokemon.clear`（`005_Battle_CatchAndStoreMixin.rb:94-112, 282-313`；`002_Battle_StartAndEnd.rb:551`）。
9. **存档是「注册表 + 值对象」聚合**：`SaveData.register(:id)` 定义 save/load/new_game 与类型校验，`compile_save_hash` 产出 `{id => value}` 哈希，Ruby `Marshal.dump` 写 `Game.rxdata`/`GameN.rxdata`；带 `essentials_version`/`game_version` 与转换器（`001_SaveData.rb:68-72`；`002_SaveData_Value.rb:202, 286-290`；`004_Game_SaveValues.rb`）。
10. **世界状态分三档**：`Game_Temp` 不入存档（瞬时）；`PokemonGlobalMetadata` 跨地图（`$PokemonGlobal`，含 `eventvars`、`pcItemStorage`、`day_care`）；`PokemonMapMetadata` 地图级（事件擦除/移动等）（`001_Game_Temp.rb`；`002_Overworld_Metadata.rb:5-130, 131-190`）。

## 2. 数据与实例（源码事实）

### 2.1 Species / Form

- `GameData::Species` 的 `DATA` 以 `id` 为键；`get_species_form(species, form)` 先拼 `"#{species}_#{form}"`，命中则用，否则回落基础 species（`Data/Scripts/010_Data/002_PBS data/008_Species.rb:157-166`）。
- `Species` 实例字段含 `species`（基础种）与 `form`（整数），以及 `base_stats/evs/growth_rate/catch_rate/happiness/moves/evolutions/...`（同文件 `:5-46, 184-232`）。
- 形态行为由 `MultipleForms` 回调注册表驱动：`getForm`（动态计算）、`getFormOnCreation`（构造时）、`onSetForm`（设置时）（`Data/Scripts/014_Pokemon/001_Pokemon-related/001_FormHandlers.rb:4-35` 及后续注册）。

### 2.2 Pokemon 个体

- 持久字段（`Data/Scripts/014_Pokemon/001_Pokemon.rb:5-99`）：`species, form, forced_form, time_form_set, exp, steps_to_hatch, hp, status, statusCount, moves, first_moves, ribbons, cool/beauty/cute/smart/tough/sheen, pokerus, happiness, poke_ball, markings, iv, ivMaxed, ev, owner, obtain_method, obtain_map, obtain_text, obtain_level, hatched_map, fused, personalID, cannot_store/cannot_release/cannot_trade` 等。
- 派生/缓存：`totalhp/attack/defense/spatk/spdef/speed` 由 `calc_stats` 计算（同文件 `:1151-1170`）；`level` 由 `exp` 反推（`:203-224`）。
- 构造：`initialize(species, level, owner = $player, withMoves = true, recheck_form = true)`（`:1209-1277`）：设定初始 form=`species_data.base_form`，随机 IV、`personalID = rand(2**16) | (rand(2**16) << 16)`，`@obtain_method = 4` 当 `Settings::FATEFUL_ENCOUNTER_SWITCH` 开，`@obtain_map = $game_map.map_id`，`@timeReceived = Time.now.to_i`；`owner` 若为 Trainer/Player 则 `Owner.new_from_trainer(owner)` 快照（`005_Pokemon_Owner.rb:30-38`）。
- form 语义：`form` getter 优先 `forced_form`，战斗中/仓库中直接用 `@form`，否则调用 `MultipleForms.getForm` 并在变化时写回（`001_Pokemon.rb:159-178`）；`form=` 会清 ability、触发 `onSetForm`、重算 stats、登记图鉴（`:171-178`）。
- 复制：`clone` 深拷贝 `iv/ivMaxed/ev/moves/owner/ribbons/first_moves`（`:1185-1207`）。

### 2.3 Trainer / Player

- `Trainer`：`name, trainer_type, id(随机32位), language, party`（`Data/Scripts/015_Trainers and player/001_Trainer.rb:5-18`）；`party_full?` 为 `party_count >= MAX_PARTY_SIZE`（`:110-112`）。
- `Player < Trainer` 追加 `character_ID, outfit, badges[8], money, coins, battle_points, soot, pokedex, has_pokedex, has_pokegear, has_running_shoes, has_box_link, has_exp_all, mystery_gifts`；`money/coins/battle_points/soot` 的 setter 用 `clamp` 限幅（`004_Player.rb:5-90`）。
- `Pokedex` 是 Player 内的子对象，按 species 记录 `seen/owned/seen_forms/seen_eggs/owned_shadow/caught_counts/defeated_counts`（`005_Player_Pokedex.rb:20-44`）。

### 2.4 Bag / Item / PC 物品存储

- `PokemonBag`：`@pockets` 是 `Hash<pocket, Array<[item_id, qty]>>`，初始按 `GameData::BagPocket.all_pockets` 建空数组（`Data/Scripts/013_Items/008_PokemonBag.rb:11-27`）。`MAX_PER_SLOT = 999`（`:11`）。
- 物品所属 pocket 由 `Item#bag_pocket` 决定，`parent_pocket` 折叠到父 pocket（`006_Item.rb:185-188`；`018_BagPocket.rb:64-70`）。
- pocket 容量 `max_slots` 默认 `-1`（无限），此时用 `当前长度 + 1` 作为上限；`can_add?/add` 调 `ItemStorageHelper`（`008_PokemonBag.rb:73-97, 166`）。
- **边界事实（需注意）**：`ItemStorageHelper.add` 在放不下全部 `qty` 时会先写入能写部分再返回 `false`（未回滚）；`remove` 在数量不足时也会删掉能删的部分再返回 `false`（`008_PokemonBag.rb:268-305`）。需要原子语义时用 `add_all`/`remove_all`（先 `can_add?`/`can_remove?` 再执行，`:99-121`）。
- `PCItemStorage`：独立类，`MAX_SIZE = 999` 槽、`MAX_PER_SLOT = 999`；初始物品来自 `GameData::Metadata.get.start_item_storage`（`008_PokemonBag.rb:173-236`）。
- `quantity` 对同一 item 的多槽求和（`ItemStorageHelper.quantity`，`:244-248`）；`qty < 0` 抛错，`qty == 0` 直接返回 true。
- `Item` 是只读数据：`pocket, price, sell_price, field_use, battle_use, flags, consumable, show_quantity, move`；`consumed_after_use? = !is_important? && @consumable`，`@consumable` 未配置时默认 `!is_important?`（`006_Item.rb:126-143, 205-207`）。

### 2.5 Switches / Variables / Self Switches / Metadata

- `Game_Switches`/`Game_Variables` 是数组包装，id 超过 5000 不读不写；switch 缺省 false、variable 缺省 0（`002_Game_Switches.rb:7-25`；`003_Game_Variables.rb:7-25`）。
- `Game_SelfSwitches` 是 Hash，键为 `[map_id, event_id, "A"|"B"|...]`（`004_Game_SelfSwitches.rb:7-24`；调用示例 `003_Interpreter.rb:328-343`）。
- `Game_Temp` 不存盘，承载 `in_battle/in_storage/menu_calling/...` 瞬时标志（`001_Game_Temp.rb:4-91`）。
- `PokemonGlobalMetadata`（`$PokemonGlobal`）：`startTime, stepcount, pcItemStorage, phone, day_care, pokedexIndex, eventvars, healingSpot, escapePoint, visitedMaps, safesave` 等跨地图状态（`002_Overworld_Metadata.rb:5-130`）。`eventvars` 键为 `[map_id, event_id]`（`003_Interpreter.rb:368-378`；`007_Game_Event.rb:98-108`）。
- `PokemonMapMetadata`（`$PokemonMap`）：`erasedEvents, movedEvents, strengthUsed, lower/higher_encounter_rate...`，地图级事件位置持久（`002_Overworld_Metadata.rb:131-190`）。
- 另有 `$map_factory`（存档 :map_factory，`PokemonMapFactory` 地图/事件状态）、`$game_player`、`$game_system`、`$game_screen` 分别入存档（`004_Game_SaveValues.rb`）。
- `GameData::Metadata` / `GameData::PlayerMetadata` 是 PBS 静态配置（`metadata.txt`/`player_metadata.txt`，编译为 `.dat`）：`start_money/start_item_storage/home/...` 与 `trainer_type/charset/home`，**不入存档**（`016_Metadata.rb:5-85`；`017_PlayerMetadata.rb:5-99`）。

## 3. 捕获写入与提交顺序（重点）

顺序（按源码调用链）：

1. **选择指令**：`pbCommandPhase` 里 `ItemHandlers.triggerCanUseInBattle` 通过后 `pbRegisterItem(idxBattler, item, ...)`；`pbRegisterItem` 立即 `pbConsumeItemInBag(item, idxBattler)` 从 `$bag` 移除（球默认 `consumed_after_use?` 为 true，因为不是 important item）——**此时球已扣**（`009_Battle_CommandPhase.rb:120-152`；`006_Battle_ActionUseItem.rb:33-56`）。
2. **投球前置校验**：`CanUseInBattle` 对 `is_poke_ball?` 的检查包括 `battle.pbPlayer.party_full? && $PokemonStorage.full?` → 显示 "There is no room left in the PC!" 并返回 false；因此**存储全满时球不能扔**（`003_Item_BattleEffects.rb:29-65`）。
3. **回合执行**：`pbUsePokeBallInBattle` → `triggerUseInBattle` → `battle.pbThrowPokeBall`（`006_Battle_ActionUseItem.rb:141-146`；`003_Item_BattleEffects.rb:324-328`）。
4. **捕获成功**：`pbThrowPokeBallSuccess` 只改个体属性（`poke_ball = ball`、`makeUnmega/makeUnprimal`、shadow moves、`record_first_moves`、snag ball 时换 owner、`forced_form = nil` 若形态有 `getForm`），然后 `@caughtPokemon.push(pkmn)`；**不立即进队伍/盒子/图鉴**（`005_Battle_CatchAndStoreMixin.rb:282-313`）。
5. **失败/未使用归还**：`pbReturnUnusedItemToBag` 在 CanUseInBattle 失败或 `pbCancelChoice` 时把物品放回 `$bag`（`006_Battle_ActionUseItem.rb:62-76`；`009_Battle_CommandPhase.rb:17-27`）；战斗结束 `pbEndOfBattle` 对每个 battler 调 `pbCancelChoice`（`002_Battle_StartAndEnd.rb:569-574`）。
6. **战斗结束统一提交**：`pbEndOfBattle` 先 `pbRecordAndStoreCaughtPokemon`（`:551`）：对每只 `@caughtPokemon`：`pbSetCaught(pkmn)`（仅 `@internalBattle` 时 `pokedex.register_caught` 计数 +1）→ `pbSetSeen` → 若未 owned 则 `set_owned` 并展示图鉴 → shadow owned → `pbStorePokemon(pkmn)`（party 未满进 party，满则 `pbStoreCaught` 进盒子）→ 循环后 `@caughtPokemon.clear`（`005_Battle_CatchAndStoreMixin.rb:94-112`；`001_Battle.rb:706-723`）。
7. **之后**：`pbGainMoney if @decision == CATCH`、Pokérus 传播、`pbCancelChoice`、形态复位（`002_Battle_StartAndEnd.rb:551-580`）。`after_battle` 随后触发 `:on_end_battle`（进化检查、黑屏、Pickup/Honey Gather）（`001_Overworld_BattleStarting.rb:305-332, 614-635`）。

**事务性判断（事实层面）**：Essentials 没有数据库式回滚。球在指令阶段先扣、失败/取消时归还；捕获成功后的图鉴/存储是顺序副作用，无回滚路径。`pbStorePokemon`（全局工具函数）在 `pbBoxesFull?` 时只提示并 `return`（不抛错、不恢复球），`Battle::Peer#pbStorePokemon` 在 `pbStoreCaught` 返回 `<0` 时也只显示 "Can't catch any more..."（`002_Utilities_Pokemon.rb:17-33`；`004_Battle_Peers.rb:5-30`）。源码注释承认存储满时球不可用（`004_Battle_Peers.rb:17-19`）。

**副作用现状**：Essentials 没有内建「任务」系统；任务/事件状态由 switches/variables/self switches/`eventvars` 在事件脚本中写入，与捕获无事务耦合。战胜训练家的记录方式是事件自开关：`pbMapInterpreter.pbSetSelfSwitch(waiting_trainer[1], "A", true) if outcome == 1`（`001_Overworld_BattleStarting.rb:490`）。

## 4. 对 Godot C# 的借鉴要点（建议，非源码结论）

- **数据分层**：静态表（Species/Form/Item/BagPocket/Metadata）用只读注册表按 id 查；运行时实例（Pokemon/Trainer/Bag/Storage）独立；不要给个体拷贝静态数据。
- **Form**：把「基础 form + forced override + 动态规则回调」分开；form 改变时重算派生属性并触发图鉴/形态钩子。
- **状态归属**：队伍归 Trainer（Player）唯一所有；Storage 独立且不持有 party 副本，用访问器委托；Bag 独立；世界状态按生命周期分瞬时/全局跨地图/地图级三层。
- **容量与溢出**：队伍 6、Box 30、Box 数 40、每槽 999、pocket 默认无限；获得/捕获按 party→box 顺序回退，全满时前置拦截（球不可用）。
- **事务**：球采用「预扣 + 失败/取消归还」；捕获成功后的图鉴/存储/计数延迟到战斗结束按固定顺序提交。C# 建议显式做预检（party 满且 storage 满则禁用球）+ 提交顺序表，必要时用「预留/提交/回滚」替代隐式顺序。
- **存档**：按 id 注册的键值聚合 + 版本号与转换器 + `.bak` 备份；C# 需自定序列化（JSON/二进制）并显式写版本迁移，不能照搬 Ruby Marshal 的对象图。

## 5. 源码索引（v22）

| 主题 | 文件 | 关键位置 |
|---|---|---|
| Pokemon 个体 | `Data/Scripts/014_Pokemon/001_Pokemon.rb` | 字段 5-99；form 159-196；initialize 1209-1277；clone 1185-1207 |
| Pokemon::Owner | `Data/Scripts/014_Pokemon/005_Pokemon_Owner.rb` | 19-45 |
| Species 数据 | `Data/Scripts/010_Data/002_PBS data/008_Species.rb` | get_species_form 157-166；initialize 184-232 |
| Form 回调 | `Data/Scripts/014_Pokemon/001_Pokemon-related/001_FormHandlers.rb` | 4-35 |
| 队伍/Trainer | `Data/Scripts/015_Trainers and player/001_Trainer.rb` | 5-18, 110-112 |
| Player | `Data/Scripts/015_Trainers and player/004_Player.rb` | 5-90 |
| Pokedex | `Data/Scripts/015_Trainers and player/005_Player_Pokedex.rb` | 20-44, 153-171, 201-226, 266-271 |
| 存储 | `Data/Scripts/014_Pokemon/001_Pokemon-related/004_PokemonStorage.rb` | 4-56, 58-70, 122-133, 150-254 |
| Bag/ItemStorage | `Data/Scripts/013_Items/008_PokemonBag.rb` | 11-27, 61-121, 173-236, 240-305 |
| Item 数据 | `Data/Scripts/010_Data/002_PBS data/006_Item.rb` | 126-143, 185-207 |
| BagPocket | `Data/Scripts/010_Data/001_Hardcoded data/018_BagPocket.rb` | 64-70, 82-160 |
| Switches/Variables/SelfSwitches | `Data/Scripts/004_Game classes/001_Switches and Variables/*.rb` | 各文件 7-25 |
| 全局/地图 Metadata | `Data/Scripts/012_Overworld/002_Overworld_Metadata.rb` | 5-130, 131-190 |
| 捕获与存储 | `Data/Scripts/011_Battle/007_Other battle code/005_Battle_CatchAndStoreMixin.rb` | 94-112, 282-313 |
| 战斗结束 | `Data/Scripts/011_Battle/001_Battle/002_Battle_StartAndEnd.rb` | 438-580 |
| 球效果/可用性 | `Data/Scripts/013_Items/003_Item_BattleEffects.rb` | 29-65, 324-328 |
| 物品消耗/归还 | `Data/Scripts/011_Battle/001_Battle/006_Battle_ActionUseItem.rb` | 33-76, 141-146 |
| 存储工具 | `Data/Scripts/019_Utilities/002_Utilities_Pokemon.rb` | 4-6, 17-33 |
| 存档 | `Data/Scripts/002_Save data/001_SaveData.rb`, `002_SaveData_Value.rb`, `004_Game_SaveValues.rb` | 68-72；202, 286-290；全文 |
| 设置常量 | `Data/Scripts/001_Settings.rb` | 258, 260 |

GitHub 链接模板：`https://github.com/Maruno17/pokemon-essentials/blob/v22/<路径>`（路径中的空格 URL 编码为 `%20`）。

## 6. 限制与未验证

- 只读 v22 tag 源码与 release/changelog；未核对 wiki 各 API 页面的逐条描述，wiki 与源码若有出入以源码为准。
- 未运行游戏验证行为；结论均为静态代码阅读。
- 捕获后的「任务副作用」在 Essentials 中没有统一机制，只能说明现有事件/开关方式；未验证是否存在官方推荐的第三方任务插件。
- v22 为 2026-11-21 发布，若上游在 v22 之后改动，tag 内代码不变但文档可能更新。
