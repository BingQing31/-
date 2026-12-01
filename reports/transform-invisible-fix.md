# 变身后透明人 —— 根因与修复（第 3 轮）

## 现象
变身（穿上一整套英雄盔甲 + 自身隐身）后：第三人称刚开始有一帧正常模型，一瞬间之后变成透明人。不崩溃。

## 根因（已定位，代码级证据）
变身外形完全靠 **GeckoLib 盔甲渲染层** 画：隐身把原版玩家身体藏掉，盔甲层画英雄模型。

移植时（GeckoLib 3 → GeckoLib 4）所有变身盔甲类的动画判定被机械替换，把「取穿着者」这一步丢了：

```java
// 1.19.2 原版
LivingEntity livingEntity = (LivingEntity) event.getExtraDataOfType(LivingEntity.class).get(0);
// 移植后变成
LivingEntity livingEntity = null;
```

紧接着的代码要解引用它：

```java
if (slot.getType() == EquipmentSlot.Type.ARMOR && livingEntity.getItemBySlot(slot) != null)
```

→ 每次 GeckoLib 处理动画都抛 NullPointerException。GeckoLib 4 的绘制顺序是 **先跑动画、再提交方块**
（`GeoArmorRenderer.actuallyRender`），动画阶段炸掉 = 这一格一件几何体都不提交 = 屏幕上什么都不画 = 透明人。

规模：**246 个文件、492 处**（每个盔甲类各有 `predicate` 与 `procedurePredicate` 两处），
全部集中在 `item/` 目录，即所有变身形态盔甲。

## 修复
`tools/fix_anim_entity.py` 批量改写：

1. 取穿着者改回 GeckoLib 4 的等价写法（已核实 `GeoArmorRenderer.actuallyRender` 会写入
   `DataTickets.ENTITY = currentEntity`，语义与 GL3 的 `getExtraDataOfType(LivingEntity.class).get(0)` 一致）：

```java
LivingEntity livingEntity = event.getData(DataTickets.ENTITY) instanceof LivingEntity wearer ? wearer : null;
```

2. 在真正用到它的那一层前加兜底（GUI / 手持等没有穿着者的上下文），取不到就放行，绝不再解引用：

```java
if (livingEntity == null) {
   return PlayState.CONTINUE;
}
```

结果：492/492 全部改完，残留 `LivingEntity livingEntity = null;` = 0。

## 顺手排查掉的其它嫌疑（都不成立，已确认）
| 嫌疑 | 结论 |
| --- | --- |
| 模型按部位隐藏后没还原（`applyBoneVisibilityBySlot`） | 渲染器都覆写了 `getHeadBone()/getBodyBone()/...` 指向模型真实骨骼名，四件套相加正好是完整模型 |
| `setCustomAnimations` 里读 `DataTickets.ENTITY_MODEL_DATA`（盔甲上下文不提供，会 NPE） | 移植版**没有任何**一处覆写 `setCustomAnimations`，0 个文件引用该 ticket |
| 动画 / geo 文件解析失败（用户日志里 3 个 `GeckoLibException: Error loading animation file`） | 上一轮已修 3 个文件；本轮用 GeckoLib 自己的 `JsonUtil.GEO_GSON` **离线全量复跑**：动画 220/220 通过、geo 209/209 通过 |
| Forge 的盔甲模型钩子没注册（`Item#initializeClient` 没被调用） | 反查字节码：`initClient()` 就在 `Item` 构造器末尾调用，注册链完整 |
| 玩家渲染器被 Player Animator 等接管 | 已加进自检日志，若被接管会直接打印类名 |

离线校验器：`tools/GlValidate.java`，跑法见本文末「复现命令」。要点是 classpath 必须用
**运行时（SRG）命名**的 MC jar，否则 GeckoLib 调 `GsonHelper.m_144784_` 会 `NoSuchMethodError`。

## 新增：渲染链路自检（只写日志，不改任何渲染行为）
`client/RenderChainProbe.java`，客户端事件驱动：

- `GeoRenderEvent.Armor.Pre`（GeckoLib 每帧每部位真实渲染前触发）记账：这次渲染时模型的
  顶层骨骼数 / 方块总数 / **当前可见骨骼数**、动画控制器是否注册、geo/动画/贴图是否命中缓存、贴图路径、渲染管线。
- 客户端 tick 汇总打印（换装瞬间立刻一次，之后每 2 秒一次），并附穿戴签名、隐身效果、玩家渲染器类名。
- 每行带结论判定，例如：
  - `② ... 渲染 0 次 → 渲染器压根没接上`
  - `③ ... 当前可见骨骼 0 根 → 【断点】所有骨骼都被隐藏 = 透明人的直接原因`
  - `⑤ ... geo=xxx(缺!)`

日志里搜 `[THIP-DIAG]`。确认修好后这个类可以整文件删掉再出一版。

## 构建与验证
| 步骤 | 结果 |
| --- | --- |
| `mc_check` / `mc_build` | 环境失败：平台检查器给 javac 的初始堆年轻代只有 1331K，JVM 在初始化阶段就死（`GC triggered before VM initialization completed`），与被改代码无关 |
| `tools/cc.py`（分批 javac，120 文件/批） | **7416 个源文件、62 批、0 错误** |
| `tools/pkg.py`（合 class + 资源 + FART official→SRG 反解） | 成功，prod jar 335.7 MB；AT 15 条转换、1 条未命中（`MultiNoiseBiomeSource preset`，与上一版相同，非致命） |
| 产物对比 | 新 22397 条目 / 旧 22390，**丢失 0**；新增 = 自检类 + 3 个匿名类 |
| 成品抽验 | 反编译 `UltramanXItem.class` 确认已改成 `animationState.getData(DataTickets.ENTITY)` + null 兜底 |
| 真实 Forge 1.20.1 服务端开服 | 见下节 |

> 注：第一次开服验证踩了坑 —— `boot_probe.sh` 开头会 `cd` 到脚本目录，我传了相对路径，
> `cp` 源不存在（脚本没有 `set -e`），于是那次其实是**只装 GeckoLib 的空服**，日志里没有模组痕迹
> （serverconfig 只有 `forge-server.toml`、没有 mars 维度）。已用绝对路径重跑，结果记录在 `reports/forge-boot-test-round3.md`。

## 复现命令
```bash
# 编译（低内存分批）
python3 tools/cc.py --batch 120 --xmx 1100m --javac /opt/jdks/java-17/bin/javac
# 打包（含 FART 反解到 SRG）
python3 tools/pkg.py            # → build/pkg/prod.jar
# 动画/geo 离线校验（必须用 srg 命名的 MC jar）
java -cp "/tmp/glv:/tmp/jarjarmc/META-INF/jarjar/mclib-20.jar:\
/data/gradle-slots/1/caches/forge_gradle/mcp_repo/net/minecraft/joined/1.20.1-20230612.114412/joined-1.20.1-20230612.114412-srg.jar:$(paste -sd: tools/classpath.txt)" \
  GlValidate src/main/resources/assets/tokusatsu_hero_completion_plan
# 残留检查
grep -rn "LivingEntity livingEntity = null;" src/main/java | wc -l   # 应为 0
```
