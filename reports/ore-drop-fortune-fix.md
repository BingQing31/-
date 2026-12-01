# 模组矿石修复记录（其他 mod 镐不掉 + 时运）

## 病根（MCR mod 通病）

1. **只认原版镐类**：MCreator 生成的 9 个矿石/矿物方块把 `canHarvestBlock`
   写成了 `手持物品 instanceof 原版PickaxeItem && tier.getLevel() >= N`。
   暮色/机械/匠魂等模组的镐不继承原版 `PickaxeItem` 类，判定直接 false →
   方块被挖掉但零掉落。
2. **假时运从未生效**：赤铁/深层铀的"时运"是手写过程（每级 Fortune 多掉 1 个），
   其门槛又依赖 `ItemStack.isCorrectToolForDrops(矿石.defaultBlockState())`。
   这两个方块虽然进了 `#minecraft:mineable/pickaxe` 标签，但没进任何
   `needs_*_tool` 标签，Forge 标准工具判定与原版镐梯队互相错位，循环从未正确触发。
3. **掉落写死在 Java 里**：`getDrops` 兜底 `singletonList(物品)` 绕过战利品表，
   时运/精准采集/爆炸衰减全部失效。

## 治法（对齐原版矿石机制）

- 删除 9 个方块里的自定义 `canHarvestBlock`，回落到 Forge 默认实现
  （`ForgeHooks.isCorrectToolForDrops` → 玩家主手 `isCorrectToolForDrops` + HarvestCheck 事件），
  自动兼容所有按规范注册的工具，其他 mod 还能用事件白名单再放行。
- 新增方块标签（追加到原版标签，replace:false）：
  - `data/minecraft/tags/blocks/needs_stone_tool.json`：hematite_block、mars_stone、
    meteor_mineral、parallel_universes_mineral（原 level>=1）
  - `data/minecraft/tags/blocks/needs_iron_tool.json`：hematite_ore（原 level>=2）
  - `data/minecraft/tags/blocks/needs_diamond_tool.json`：deepslate_uranium_ore、
    meteorite、intermediate_meteorite、senior_meteorite（原 level>=3）
  - `#minecraft:mineable/pickaxe` 标签工程里原本就有这 9 个方块，不用动。
- 新增战利品表（原版生矿格式：精准采集→掉落方块本身；否则时运 `ore_drops`
  加成 + `explosion_decay`）：
  - `data/tokusatsu_hero_completion_plan/loot_tables/blocks/hematite_ore.json` → hematite
  - `.../deepslate_uranium_ore.json` → raw_uranium
  - `.../meteor_mineral.json` → plasma_debris
- 删除手写假时运过程：`HematiteOreSYProcedure`、`DeepslateUraniumOre1Procedure`，
  方块里的 `onDestroyedByPlayer` 调用一并移除。
- `ParallelUniversesMineralPHProcedure`（盲盒抽取逻辑保留）：门槛从
  `instanceof TieredItem && level>=1` 改为 `player.hasCorrectToolForDrops(被挖方块状态)`，
  与其他方块同一标准。

## 验证

- 容器内用与工程一致的 JDK 17 + 真实依赖（forge 47.4.0 mapped_official + libs + MC 库）
  全量编译 7424 个源文件：零错误（`-J-Xmx1400m` 与 3g 均通过）。
- build.gradle 的 javac fork 内存从 3584m 降到 1536m（验证过够用，降低 OOM 风险）。
- 新战利品表/标签 JSON 全部通过语法校验。

## 备注

- mc_check/mc_build 的平台校验进程连续被系统终止（`GC triggered before VM
  initialization completed` / 退出码 `-9`），与本轮代码无关，是构建容器内存被挤占；
  成品 jar 需待构建环境空闲后重试产出。

## 补记（6.5.3 打包完成）

- 平台校验器单进程 javac 仍在外部编译机上被 OOM 杀掉（本容器实测内存峰值仅 115MB，
  非本地问题；连续 4 次复现）。按前几轮既定管线分块编译：
  62 批 × 120 文件 × `-J-Xmx1100m`，全部 rc=0 零错误（reports/pkg-653.log）。
- `tools/pkg.py` 合入 14924 个 class，AT 15 条转换 0 未命中，FART 重混淆
  official→SRG 成功；成品抽查：SRG 方法名齐全、无官方名残留。
- 资源核对：三张新战利品表、三张 needs_*_tool 标签、终止器贴图/模型/译名
  均已打进 jar；mods.toml 版本 6.5.3；PlayerAnim 前置照旧内嵌。
- 产物：`dist/tokusatsu_hero_completion_plan-6.5.3.jar`（335.9 MB，
  sha256 前缀 5da4b3da2b23a58b），下载指针已切到它。
- 版本号升 6.5.2 → 6.5.3（build.gradle、tools/pkg.py、Mod 主类注释三处同步）。
- 检查器提示的 608 个"缺模型"物品为 MCreator 导出时就没有的旧账，与本次改动无关。
