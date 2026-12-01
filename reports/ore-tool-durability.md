# 为什么挖掘压缩矿镐子不掉耐久（6.6.5）

## 0. 结论

只有**压缩矿物**那 10 种方块不掉耐久，原因不是「忘写耐久逻辑」，而是我们自己把原版破坏流程
拦了：压缩矿的可挖掘次数机制靠 `BlockEvent.BreakEvent` + `event.setCanceled(true)` 接管掉落，
而原版扣耐久的那一句代码**排在 BreakEvent 之后**，事件一被取消，那句就永远执行不到。

普通矿（流星、陨星、中级陨星、高级陨星、多元宇宙矿石）走的是原版流程，耐久一直是正常掉的。

## 1. 字节码证据（1.20.1 Forge 47.4.0，官方映射 jar 实拆）

`net.minecraft.server.level.ServerPlayerGameMode#destroyBlock(BlockPos)`：

```
  22: invokestatic  ForgeHooks.onBlockBreakEvent(...)   // ← 这里抛 BlockEvent.BreakEvent
  27: iconst_m1
  28: if_icmpne     33
  31: iconst_0
  32: ireturn                                          // ← 事件被取消 → 直接 return，后面全不执行
 121: isCreative() → removeBlock → ireturn             // ← 创造模式在扣耐久之前就返回
 180: invokevirtual ItemStack.mineBlock(Level, BlockState, BlockPos, Player)   // ← 扣耐久唯一入口
```

`net.minecraft.world.item.DiggerItem#mineBlock`（镐/铲/斧的共同父类）：

```java
if (!level.isClientSide && state.getDestroySpeed(level, pos) != 0.0F) {
    stack.hurtAndBreak(1, entity, slot -> slot.broadcastBreakEvent(...));   // 恰好 1 点
}
```

即：扣几点、未损坏（Unbreaking）豁免、工具挖断时的处理，全在工具自己的 `mineBlock` 里。

`CompressedOreListener` 是全工程**唯一**订阅 `BlockEvent.BreakEvent` 的类（已 grep 确认），
其余掉落类改动都没碰这条链路，所以问题范围就是压缩矿。

## 2. 修法

文件：[CompressedOreListener.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/block/listener/CompressedOreListener.java)

新增私有方法 `damageToolForMining(ServerLevel, Player, ItemStack, BlockState, BlockPos)`，
内部只有一句 `tool.mineBlock(level, state, pos, player)`，并在两处调用：

| 挖掘情形 | 6.6.4 及以前 | 6.6.5 |
| --- | --- | --- |
| 合格镐正常挖一次（消耗 1 次、出产物） | 不掉耐久 | **掉 1 点** |
| 次数耗尽的最后一挖 | 不掉耐久 | **掉 1 点** |
| 精准采集拆走本体 | 不掉耐久 | **掉 1 点** |
| 工具等级不足（挖不动、方块保留） | 不掉 | 不掉（没有成功破坏，与原版语义一致） |
| 创造模式 | 不掉 | 不掉（照原版：`isCreative` 在 `mineBlock` 之前就返回） |

设计取舍：

- 走 `ItemStack#mineBlock` 而**不是**直接 `hurtAndBreak(1, ...)`：这样耐久量、未损坏附魔、
  挖断时的处理都由工具自己的 `mineBlock` 决定。原版镐、其他模组的镐、以及本模组那几把
  `PickaxeItem` 派生工具（布莱克恩多角镐、钻鞭、青龙棍）行为都和挖普通矿石完全一致。
- 扣耐久的调用放在**产出掉落之后**：查原版字节码发现，`ServerPlayerGameMode#destroyBlock` 在
  `mineBlock`（偏移 180）之前先在偏移 146 `ItemStack.copy()` 了一份主手物品（槽 7），
  掉落走的是 `Block.playerDestroy(…, 槽7)` —— 即原版本来就保证「镐子正好在这一挖挖断也不丢时运」。
  我们先用 `tool` 跑完战利品表、再扣耐久，效果与原版一致，不会因工具清空而少产。
- 每次一挖仍只消耗 1 点，等价于「挖一块普通矿」的成本；压缩矿的价值在于一次放置能反复出矿，
  而不是挖起来免费。要改成每挖一次扣 2~3 点也只需一行。

## 3. 构建与校验

全量 `mc_check` 依旧在 7433 个源文件处被容器 OOM（`javac 退出码 -9`，与历轮同样的环境上限，
非代码错误），沿用已验证的增量流水线：

1. JDK 17 `javac --release 17` 单编 `CompressedOreListener.java`
   （classpath = `tools/classpath.txt` + `dist/…-6.6.4.jar`），0 error；
2. Forge Renamer（FART 2.0.4）`--reverse` official→SRG，rc=0；
3. 复制 6.6.4 → 6.6.5，替换 1 个 class + `mods.toml`/`MANIFEST.MF` 版本号；
   注意 `jar --update` 会吞掉 `META-INF/MANIFEST.MF` 条目，已用 `jar -u --manifest` 补回并逐字段核对。

| 校验项 | 结果 |
| --- | --- |
| `unzip -t` | No errors detected，22484 条目（与 6.6.4 一致） |
| jar 内新类 | 含 `damageToolForMining`，两处调用点（偏移 250 / 385） |
| SRG 引用 | `ItemStack.m_41686_(Level;BlockState;BlockPos;Player;)V`；反查 TSRG 151227 行 = `mineBlock`，描述符逐字一致 → 运行期不会 `NoSuchMethodError` |
| 其余 SRG 名与 6.6.4 同类比对 | `m_41619_`(isEmpty)、`m_150110_`(getAbilities)、`f_35937_`(instabuild) 全部一致 |
| 内嵌前置 | `META-INF/jars/player-animation-lib-forge-…jar` 仍在，Forge 报 `Found 2 dependencies` |
| 真 Forge 1.20.1 专用服务端 | `testrun/boot-665b.log`（最终 jar 重跑）：模组以 **6.6.5** 装载，`Done (2.399s)`，新建世界并保存区块；无 `NoSuchMethod/Verify/Linkage/NoClassDef` |
| 未损坏附魔生效位置 | `ItemStack#hurt(int, RandomSource, ServerPlayer)` 里读 `Enchantments.UNBREAKING`（字节码确认）→ 走 `mineBlock` 就自动享受 |
| 已知无害项 | 开服后作者内置的「非法IP」白名单检查抛异常（6.5.x 起历史版本同样存在，单人游戏不受影响） |

## 4. 没能自测的部分（诚实说明）

挖掘是玩家交互行为，容器只能跑专用服务端、没有玩家实体，**「挖一下看耐久条掉不掉」必须你在
游戏里验一次**。逻辑链（拦截点 → 唯一原版扣耐久入口 → 补调用 → SRG 名字对得上 → 类装载成功）
已逐环核过。

## 5. 改动清单

- 改：`src/main/java/.../block/listener/CompressedOreListener.java`（+1 helper、+2 调用、注释）
- 改：`tools/pkg.py`（VERSION 6.6.4 → 6.6.5）
- 新：`dist/tokusatsu_hero_completion_plan-6.6.5.jar`（352 MB，功能同 6.6.4）
