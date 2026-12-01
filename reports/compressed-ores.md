# 压缩矿物（第 20 条需求）

## 内容
新增 5 种压缩矿方块（创造标签「材料」，give ID 见下）：

| 方块 ID | 中文名 | 产物来源（原矿） | 工具等级 |
|---|---|---|---|
| compressed_meteor_mineral | 压缩流星矿石 | meteor_mineral | 石镐+ |
| compressed_meteorite | 压缩陨星 | meteorite | 钻石镐+ |
| compressed_intermediate_meteorite | 压缩中级陨星 | intermediate_meteorite | 钻石镐+ |
| compressed_senior_meteorite | 压缩高级陨星 | senior_meteorite | 钻石镐+ |
| compressed_parallel_universes_mineral | 压缩多元宇宙矿石 | parallel_universes_mineral（loot: blocks/parallel_dl） | 石镐+ |

## 机制
- 外观：继承原矿模型贴图 + 方块实体渲染器叠加 `RenderType.glint()` 流动附魔光辉 + 随机 ENCHANT 粒子；emissiveRendering 使贴图画面上发光，方块自带亮度 2。
- 放置时随机 10~50 次可挖掘（6.6.7 起从 10~1000 削弱；方块实体字段 Uses，NBT 持久化）；带 BlockEntityTag 的物品放置时恢复原次数。
- 方块六个面都写着剩余可挖掘次数（客户端方块实体渲染器用原版字体贴面绘制，不占额外贴图）。
- 每次用合格镐挖掘：拦截原版破坏（BreakEvent cancel），产出一份原矿战利品表掉落（流星/多元宇宙走时运 apply_bonus；陨星系列表身无时运函数），次数 -1，方块保留；次数耗尽方块消失。
- 精准采集挖掘：直接掉落本体物品（BlockEntityTag 保存剩余次数），不消耗次数、不产产物。
- 工具等级不足/徒手：破坏被拦截、方块不消耗（推回客户端消残影）。
- 创造模式：直接拆除（带精准采集仍掉本体）。
- 压缩方块自身战利品表为空（防爆破白嫖，也避免与手动掉落重复）。
- 已加入 mineable/pickaxe、needs_stone_tool / needs_diamond_tool 标签，兼容其他模组按规范注册的镐。

## 涉及文件
新增：
- src/main/java/net/mcreator/tokusatsuherocompletionplan/block/CompressedOreBlock.java
- .../block/entity/CompressedOreBlockEntity.java
- .../block/renderer/CompressedOreGlintRenderer.java
- .../item/CompressedOreBlockItem.java
- .../block/listener/CompressedOreListener.java
- 资源：blockstates/models(block)/models(item)/loot_tables ×5，lang(en/zh) 5 条

修改：
- init/TokusatsuHeroCompletionPlanModBlocks.java（5 方块）
- init/TokusatsuHeroCompletionPlanModBlockEntities.java（共享 BlockEntityType）
- init/TokusatsuHeroCompletionPlanModItems.java（5 物品）
- init/TokusatsuHeroCompletionPlanModTabContents.java（材料页 5 条）
- block/listener/ClientListener.java（BER 注册）
- data/minecraft/tags/blocks/{mineable/pickaxe,needs_stone_tool,needs_diamond_tool}.json

## 验证状态
- 工程同款 JDK 17 javac + 平台真实类路径全量编译通过（EXIT=0，14929 个 class，含全部新类）。
- mc_build 因宿主机过载（load 12–88 持续 2 小时）反复超时未完成，等待空闲窗口重跑。

## 第 8 轮（继续）验证补记
- 新增 JSON 全部 json.load 通过；configured/placed/biome_modifier 引用的方块名、特性名、
  数量（count 4/3/2/2/1，size 6/5/4/3/3）逐项与注册代码比对一致。
- miners jar 内确认 `data/miners/dimension/miners_heaven.json`，硬编码维度 ID `miners:miners_heaven` 无误。
- 全量 62/62 批 JDK 17 编译通过（7431 源文件 0 错误；容器默认 javac 21 对 MCreator 巨型 lambda
  有 DeferredAttr 断言 bug，必须用 /opt/jdks/java-17）。
- mc_build/mc_check 单次全量 javac 超容器 6.4GB cgroup 上限被 SIGKILL（-9），非代码问题；
  沿用既有分批管线 pkg.py 打包：14931 class，AT 15/15，FART rc=0，
  反混淆校验「漏改 0 种、恒等名 0 种」，内嵌 player-animation 前置。
- 成品：dist/tokusatsu_hero_completion_plan-6.6.0.jar（352MB），mods.toml version=6.6.0。

# 联动：压缩矿物只在矿工天堂维度生成（第 20 条需求）

参考模组：矿工天堂与元素物品（Miner's Heaven + Elemental Items，modId `miners`，1.20.1 Forge），
用户提供其 jar 作为素材。该模组自带维度 `miners:miners_heaven`（固定生物群系，
y -64~191，地形为 stone/deepslate/tuff/granite/diorite/andesite/cobblestone/gravel 家族，
且该模组自己就用 `DimensionGatedOreFeature` 做同类维度门控，本次实现照同一思路）。

## 方案
- 新自定义特性类型 `tokusatsu_hero_completion_plan:dimension_gated_ore`
  （`world/features/DimensionGatedOreFeature`，继承原版 `OreFeature`）：
  生成时检查 `level.dimension()`，只有 `miners:miners_heaven`（或在维度标签
  `#tokusatsu_hero_completion_plan:compressed_ore_dimensions` 里）才真正放矿脉，否则直接跳过。
- 5 种压缩矿各一组 configured/placed feature（`*_compressed_*_ore.json`），
  replace 上述 8 种地形方块；稀有度低于原矿：
  压缩流星 count4/size6、压缩陨星 count3/size5、中级 count2/size4、高级 count2/size3、多元宇宙 count1/size3，
  高度 above_bottom 2 ~ below_top 64。
- 一个 `forge:add_features` biome modifier（biomes=forge:any，step=underground_ores）挂载全部 5 个 placed feature；
  维度限制完全交给代码门控 —— 与 miners 模组同款做法，**矿工天堂模组不在场时零报错、只是不生成**，
  不存在未知生物群系 ID 解析失败的问题。
- 时运机制对自然生成的方块同样生效：方块实体 `uses<=0` 时首次挖掘自动 roll 10~50 次，
  所以 `onPlace` 在生成期没跑也不影响玩法。

## 涉及文件
新增：
- world/features/DimensionGatedOreFeature.java
- init/TokusatsuHeroCompletionPlanModFeatures.java
- worldgen/configured_feature/compressed_{5 种}_ore.json
- worldgen/placed_feature/compressed_{5 种}_ore.json
- forge/biome_modifier/compressed_ores_miners_heaven_biome_modifier.json
- tags/dimension/compressed_ore_dimensions.json（扩展点，默认空）

修改：
- TokusatsuHeroCompletionPlanMod.java（构造器接上 Features.REGISTRY）

# 联动扩展：基础矿也刷进矿工天堂（第 21 条需求）

流星(meteor_mineral)、陨星(meteorite)、中级陨星(intermediate_meteorite)、
高级陨星(senior_meteorite)、多元宇宙矿石(parallel_universes_mineral) 5 种原矿，
新增专用 dimension_gated_ore 特征，仅在 miners:miners_heaven（矿工天堂）内自然生成：

| placed feature | size | count/区块 | 高度 |
|---|---|---|---|
| miners_heaven_meteor_mineral | 10 | 10 | -48~80 |
| miners_heaven_meteorite | 6 | 4 | -48~56 |
| miners_heaven_intermediate_meteorite | 5 | 3 | -48~40 |
| miners_heaven_senior_meteorite | 4 | 2 | -48~32 |
| miners_heaven_parallel_universes_mineral | 8 | 5 | -48~64 |

- 替换目标：stone/cobblestone/granite/diorite/andesite/deepslate/tuff/gravel（矿工天堂地形方块族）。
- 新增 biome_modifier `base_ores_miners_heaven_biome_modifier.json`（forge:add_features, step=underground_ores）。
- 原版主世界生成（meteor_mineral/parallel_universes_mineral 旧特征）不受影响：
  门控特征在其他维度直接 return false，等价零成本。
- 纯数据包改动，无 Java 变更。

## 交付状态（第 21 条需求）
- 纯数据包改动（11 个 JSON），无 Java 变更；6.6.0 jar 已含 dimension_gated_ore 特征类。
- 基于 6.6.0 复制生成 dist/tokusatsu_hero_completion_plan-6.6.1.jar：zip 更新 11 个资源条目 + mods.toml 版本号；
  unzip -t 完整性校验通过。
- mc_check 全量 javac 仍因容器内存上限 SIGKILL（-9，已知环境问题，非代码错误）。

# 崩溃修复：RuleTest 语法不兼容 1.20.1（第 22 条需求）

用户新建世界崩溃：`Failed to parse ... configured_feature/miners_heaven_*.json`，
根因 `Unknown registry key in ResourceKey[minecraft:root / minecraft:rule_test]: minecraft:matching_blocks`。

- `minecraft:matching_blocks` + `blocks:[...]` 是 1.21 起的新名字。1.20.1 的 OreConfiguration
  target 走 RuleTest 注册表，合法键只有：always_true / block_match / blockstate_match /
  tag_match / random_block_match / random_blockstate_match。
- **受影响文件共 10 个**：5 个 miners_heaven_*（本轮新增）+ 5 个 compressed_*（6.6.0 起就写错，
  崩溃日志只贴出后 5 个条目）。
- 修复：每个 configured_feature 的 target 改为
  `tag_match minecraft:base_stone_overworld`（覆盖 stone/花岗岩/闪长岩/安山岩/deepslate/tuff）
  + `block_match minecraft:cobblestone` + `block_match minecraft:gravel`，
  覆盖方块与原来完全一致；size/state 不变。
- 交付 6.6.2：基于 6.6.1 替换 10 个 JSON + mods.toml 版本号 6.6.2；
  unzip -t 通过、jar 内容与工程源码逐文件 diff 一致、biome_modifier→placed→configured
  引用链完整、predicate_type 全量合法性扫描无残留。

# 交付 6.6.7：次数 10~50 + 六面写剩余次数（第 23 条需求）

- 6.6.6 只修了「挖压缩矿崩服」；本轮的「次数削弱到 10~50 + 每个面写剩余次数」终于
  进了成品 6.6.7（源码早改好、jar 之前还是 6.6.6）。
- 同时修掉方块实体渲染器里 `blockEntity.getBlockState()/getBlockPos()` 的漏改名隐患
  （接收者是模组子类、方法继承自原版 BlockEntity，打包时名字会被漏改 → 看压缩矿崩客户端）。
- 明细、字节码证据、验证结果见 [compressed-ore-667.md](compressed-ore-667.md)。
