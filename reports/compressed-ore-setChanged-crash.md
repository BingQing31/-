# 挖压缩矿就崩服（6.6.6）

## 0. 结论

6.6.5 里只要挖一下压缩矿物（流星、陨石、中级陨石、高级陨石、多元宇宙矿石那 10 种带
"可挖掘次数"的方块），服务端立刻抛

```
java.lang.NoSuchMethodError: 'void net.mcreator.tokusatsuherocompletionplan.block.entity.CompressedOreBlockEntity.setChanged()'
  at ...block.listener.CompressedOreListener.onCompressedOreBreak(CompressedOreListener.java:102)
  at ...ForgeHooks.onBlockBreakEvent(...)
```

这是**打包最后一步的名字重映射漏改**，不是逻辑写错：源码里 `setChanged()` 写法完全合法，
编译也没问题，只有发布出去的 jar 里那个名字没被改成运行期名字。

## 1. 为什么会漏

Forge 1.20.1 的成品 jar 用的是「生产名」（SRG）：原版的 `setChanged()` 在游戏里其实叫
`m_6596_()`。打 jar 的最后一步（`reobfJar` / FART `--reverse`）按映射表把 official 名换成
生产名，而**映射表里只有原版的类**，模组自己的类不在表里。

于是：

| 写法 | 字节码里的接收者 | 会不会被改名 |
| --- | --- | --- |
| `((BlockEntity) be).setChanged()` | 原版 `BlockEntity` | 会 → `m_6596_()` |
| `be.saveAdditional(tag)`（本类重写过） | 模组类，但方法在自己类里声明了 | 会 |
| `blockEntity.setChanged()`（`blockEntity` 是模组子类，方法继承来的） | 模组 `CompressedOreBlockEntity` | **不会** → 留着 `setChanged` |

运行期 `BlockEntity` 里只有 `m_6596_`，所以这条调用一执行就 `NoSuchMethodError`，而它挂在
`BlockEvent.BreakEvent` 上，等于「一挖就崩」，且崩的是服务端 tick 循环（存档直接停）。

## 2. 修法

[CompressedOreBlockEntity.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/block/entity/CompressedOreBlockEntity.java)
里加一个自己的方法，把继承来的调用包一层：

```java
public void markUsesDirty() {   // 名字不在映射表里，打包时不会被碰
   super.setChanged();          // super 的接收者是原版 BlockEntity，会被正常改成 m_6596_
}
```

[CompressedOreListener.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/block/listener/CompressedOreListener.java)
里原来那句 `blockEntity.setChanged();` 改成 `blockEntity.markUsesDirty();`，并在注释里写清
这条约定：**对模组子类调原版继承来的方法时，接收者的声明类型要写原版类型，或者像这样在本类里包一层。**

## 3. 字节码证据（成品 jar 实拆）

`javap -p -c -cp dist/tokusatsu_hero_completion_plan-6.6.6.jar …CompressedOreBlockEntity`：

```
public void markUsesDirty();
   1: invokespecial #56   // Method net/minecraft/world/level/block/entity/BlockEntity.m_6596_:()V
protected void m_183515_(net.minecraft.nbt.CompoundTag);      // saveAdditional 重写，正常改名
public void m_142466_(...)                                     // load
public net.minecraft.nbt.CompoundTag m_5995_();                // getUpdateTag
```

`…CompressedOreListener` 调用点：

```
408: invokevirtual #210   // Method net/mcreator/.../CompressedOreBlockEntity.markUsesDirty:()V
```

右边这个名字在类里真的声明了（public，同名同描述符），不需要改名；左边的 `m_6596_` 在
测试服真正的运行期 SRG jar 里长这样：

```
$ javap -p -cp testrun/libraries/.../server-1.20.1-...-srg.jar net.minecraft.world.level.block.entity.BlockEntity
  public void m_6596_();
```

两边对得上 → 调用链闭合。

## 4. 全量自检（防止同类坑还在别处）

新写 [tools/link_audit.py](../tools/link_audit.py)：解析成品 jar 全部 class，扫「接收者是模组类」
的成员引用，沿 jar 内继承链找；找不到、且继承链离开 jar 的那一步是原版类、名字又是官方名
（描述符一起比）→ 报「漏改名嫌疑」。

| jar | 已检查引用 | 方法嫌疑 | 字段嫌疑 |
| --- | --- | --- | --- |
| 6.6.5（用户崩的那个） | 107933 | **1**（正是 `setChanged()V`） | 0 |
| 6.6.6（本轮产物） | 107933 | **0** | 0 |

工具本身也用 6.6.5 校准过：它只报那一处，GeckoLib 一大堆同名方法（`getTextureLocation`、
`model`、`body`）都被正确排除，没有噪音。

## 5. 构建与校验

全量 `mc_check` 在这台容器里依旧被信号杀掉（历轮同样的环境上限：这回报 `退出码 -9`，
上一次报 `退出码 1 / Error occurred during initialization of VM`，都是检查器进程被杀，
不是代码错误），所以沿用历轮验证过的流水线：

1. `python3 tools/cc.py --fresh --batch 120 --xmx 1600m`：**62 批 / 7433 个源文件全量重编，0 error、0 oom**；
2. `python3 tools/pkg.py`：合并 class + 资源 + AT 转换（15 条，未命中 0）+ 打 dev jar（335.7 MB）
   + FART `--reverse` reobf（rc=0）+ 内嵌 Player Animator（177.2 KB）；
3. 版本：`gradle.properties`/`build.gradle`/`mods.toml`/`MANIFEST.MF` 均为 6.6.6；
4. `unzip -t`：`No errors detected`，22485 个条目；
5. 真 Forge 1.20.1 专用服务端（`testrun/boot666.log`）：模组以 **6.6.6** 装载，
   `Done (2.773s)!`，JarInJar 拉到 2 个依赖（内嵌的 Player Animator 生效）；
6. 开服后作者内置的「非法IP」白名单检查抛异常 —— 6.5.x 起每版都有，单人游戏不受影响。

顺手把 `build.gradle` 的编译叉堆从 3072m/1024m 调成 1536m/512m（历轮验证过够用），
降低把容器内存顶爆的概率。

## 6. 没能自测的部分（诚实说明）

容器里跑的是专用服务端、没有玩家实体，**BreakEvent 只有玩家挖方块才会触发**，所以
「进游戏挖一下压缩矿物」必须你验证；这里能证明的是：调用链每一环的名字在运行期都真实存在、
且全 jar 没有第二处同类隐患。

## 7. 改动清单

- 改：`CompressedOreBlockEntity.java`（新增 `markUsesDirty()` + 成因注释）
- 改：`CompressedOreListener.java`（改调用点 + 约定注释）
- 改：`tools/pkg.py`（VERSION 6.6.5 → 6.6.6）
- 改：`build.gradle`（编译叉堆 1536m/512m，加 `-XX:NewSize=256m`）
- 新：`tools/link_audit.py`（成品 jar 的漏改名自检，以后每版都能跑）
- 新：`dist/tokusatsu_hero_completion_plan-6.6.6.jar`（352 MB）
