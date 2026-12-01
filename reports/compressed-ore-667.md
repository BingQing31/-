# 压缩矿：次数削到 10~50 + 六个面写剩余次数（交付 6.6.7）

## 0. 这一轮到底补了什么

上一轮把「挖压缩矿崩服」修好、发了 6.6.6；你要的
**「可挖掘次数削弱到 10~50、方块每个面都写剩余可挖掘次数」**
虽然源码已经改好，但成品 jar 还停在 6.6.6，没有真正发出去。
这一轮把它补进 **6.6.7**，并在核对字节码时发现、修掉了一个同类隐患：

> 方块实体渲染器里 `blockEntity.getBlockState()` / `blockEntity.getBlockPos()`
> 的接收者写的是本模组的 `CompressedOreBlockEntity`，而这两个方法是从原版
> `BlockEntity` 继承来的 —— 打 jar 的最后一步同样会把它们漏改名（只认映射表里的类），
> 运行期 `CompressedOreBlockEntity` 里并没有 `getBlockState`/`getBlockPos` 这两个名字。
> 后果是**玩家一看到压缩矿、客户端一渲染就可能 NoSuchMethodError 崩客户端**
> （和 6.6.5 的 `setChanged` 是同一类问题，只是这次在渲染器里）。

修法：在渲染器里先把方块实体赋给一个声明为原版 `BlockEntity` 的局部变量再调用，
接收者变成映射表里的类，改名就不会漏。

## 1. 当前玩法

- 放置（或自然生成、第一次被挖）时随机 **10~50** 次；方块实体字段 `Uses` 存盘。
- 老存档里 51~1000 次的方块，读档时在 `load()` 里截断成 50；
  带 `BlockEntityTag` 的旧物品放置时也走 `load()`，同样截断。
- 六个面都用原版字体写当前剩余次数（白字 + 黑色 8 向描边，全亮度），不占额外贴图。
- 每挖一次：产出原矿产物（受时运影响）、扣 1 点镐耐久、次数 -1；
  次数归零方块消失；精准采采集直接掉本体并保留次数；工具等级不够挖不动。
- 玉（Jade）的悬浮提示里也会显示剩余次数。
- 精准采集掉下来的本体物品：图标会闪附魔光（`isFoil` 看剩余次数），悬浮提示显示次数；
  老物品里超过 50 的次数按 50 显示 / 放置时截断到 50（`CompressedOreBlockEntity.MAX_USES`）。

## 2. 数字会不会“挖一下不变”

会实时变。`CompressedOreListener` 每次消耗次数后调用
`level.sendBlockUpdated(pos, state, state, 3)`；1.20.1 的
`ServerLevel.sendBlockUpdated` 无条件走 `chunkSource.blockChanged(pos)`，
`ChunkHolder.broadcastChanges` 在发 `ClientboundBlockUpdatePacket` 的同时会
`broadcastBlockEntity`（`BlockEntity.getUpdatePacket()` → `getUpdateTag()` 里带 `Uses`）。
所以客户端方块实体的次数会在同一 tick 更新，六个面的数字跟着变，不用重进世界。
（本轮把这条链路在反编译源码里逐层对过。）

六面文字的坐标：字号取 0.0625（8 像素字高 = 半个方块），`TEXT_Y = -4`
正好让 8 像素高的字在方块面中心（`BakedGlyph.render` 的 y 是字形顶端，见
`up - 3.0F` / `down - 3.0F` 的算法）；四个侧面都验证过“从外面看字是正的”，
顶面按“北在上、东在右”的惯例摆。

## 3. 字节码证据（成品 jar 实拆）

```
$ javap -p -c -cp dist/…-6.6.7.jar …block.renderer.CompressedOreGlintRenderer
  … // Method net/minecraft/world/level/block/entity/BlockEntity.m_58900_:()L…BlockState;   ← getBlockState
  … // Method net/mcreator/…/CompressedOreBlockEntity.getUses:()I                              ← 自己声明的
  … // Method net/minecraft/world/level/block/entity/BlockEntity.m_58899_:()L…BlockPos;      ← getBlockPos
```

`CompressedOreBlockEntity`：

```
markUsesDirty() → invokespecial BlockEntity.m_6596_()V      （setChanged，6.6.6 的修法还在）
m_183515_(CompoundTag) → super.m_183515_                    （saveAdditional）
m_142466_(CompoundTag) → super.m_142466_                    （load）
m_5995_() → super.m_5995_                                  （getUpdateTag）
```

`testrun/.../server-1.20.1-…-srg.jar` 里这些 SRG 名真实存在，调用链闭合。

## 4. 自检结果

| 检查 | 结果 |
|---|---|
| 全量编译（JDK 17，`tools/cc.py`，62 批 / 7433 源文件） | 62/62 rc=0，**0 error** |
| 打包（`tools/pkg.py`） | 合并 14934 class；AT 15 条未命中 0；FART `--reverse` rc=0；内嵌 Player Animator 177.2 KB |
| `unzip -t` | No errors detected |
| `tools/link_audit.py`（成品 jar 全量「接收者为模组类」调用） | 107936 处引用，**方法 0 / 字段 0 处漏改名嫌疑** |
| 真 Forge 1.20.1 专用服务端（`testrun/boot667.log` / `boot667b.log`） | 两次都以 **6.6.7** 装载，`Done (2.498s)!` / `Done (2.475s)!`，JarInJar 拉到 2 个依赖 |
| 开服后作者内置「非法IP」白名单异常 | 6.5.x 起每版都有，单人游戏不受影响 |

编译注意：容器默认 `javac` 是 21，跑 MCreator 的巨型 lambda 会 OOM/断言失败；
必须用 `/opt/jdks/java-17/bin/javac`（本轮第一次用 21 时 b035 批 `OutOfMemoryError`，
换 17 后 62 批全部通过）。

## 5. 没能自测的部分（诚实说明）

容器里只有专用服务端，没有渲染画面，**六面数字的最终观感（大小、朝向、颜色）
要你进游戏看一眼**。如果觉得某个面的字歪了/太挤/看不清，告诉我，改
`CompressedOreGlintRenderer` 里的 `FACE_OFFSET`、`TEXT_SCALE`、`TEXT_Y` 或颜色即可。

## 6. 改动清单

- 改：`src/main/java/…/block/renderer/CompressedOreGlintRenderer.java`
  （继承方法调用改走原版 `BlockEntity` 声明类型 + 成因注释）
- 改：`src/main/java/…/block/entity/CompressedOreBlockEntity.java`（`MAX_USES` 改为 public，供物品提示截断）
- 改：`src/main/java/…/item/CompressedOreBlockItem.java`（`isFoil`：带次数的本体物品闪附魔光；提示按 50 截断）
- 改：`tools/cc.py` 无改动；`tools/pkg.py` VERSION 已是 6.6.7
- 新：`dist/tokusatsu_hero_completion_plan-6.6.7.jar`（352 MB）
- 新：`reports/cc-round11.log`、`reports/pkg-round11.log`、`reports/pkg-round11b.log`、`reports/link-audit-667.log`
- 新：`testrun/boot667.log`、`testrun/boot667b.log`（真实服务端起服验证，两次）
