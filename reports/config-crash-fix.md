# THIP 6.5.2 · 1.20.1 —— 第 2 轮真跑：进不去世界的第二个病根（刷怪配置）

## 结论

用户新日志（`latest.log`，19:06:43）里的崩溃不是启动阶段，而是**进世界之后第一 tick 自然刷怪**：

```
net.minecraft.ReportedException: Exception ticking world
Caused by: java.lang.NullPointerException: Cannot get config value before spec is built
    at ForgeConfigSpec$ConfigValue.get(ForgeConfigSpec.java:842)
    at OverWorldLDSXProcedure.execute(OverWorldLDSXProcedure.java:9)
    at SandPandonEntity.lambda$init$0(SandPandonEntity.java:95)
    at SpawnPlacements.m_217074_(SpawnPlacements.java:65)      <- 自然刷怪判定
    at NaturalSpawner ...
```

病根在**移植时的反编译重排**，跟上一轮的生物群系是两类独立问题：

[THIPConfigureConfiguration.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/configuration/THIPConfigureConfiguration.java)
被反编译成

```java
public static final Builder BUILDER = new Builder();
public static final ForgeConfigSpec SPEC = BUILDER.build();          // ← 先 build
public static final ConfigValue<Boolean> ULTRAMANSERIES = BUILDER.comment(...).define(...);  // ← 后 define
```

而 Forge 的 `Builder.build()`（`ForgeConfigSpec.java:613-622`）只做一件事：

```java
ForgeConfigSpec ret = new ForgeConfigSpec(storage, valueCfg, levelComments, levelTranslationKeys);
values.forEach(v -> v.spec = ret);      // 只挂「此刻已经 define 出来的」项
```

所以在 build() 之后才 define 的三个开关，内部 `spec` 字段永远是 null；
`ConfigValue.get()` 第一行就是 `Preconditions.checkNotNull(spec, "Cannot get config value before spec is built")`
→ 一刷怪就炸整个集成服务端 → 表现就是「直接进不去」。

对照原作 1.19.2 jar 的字节码（javap），`<clinit>` 顺序是 `push → define×3 → pop → build`，
反编译按「字段声明顺序」把初始化搬出来时才排错。修复就是把顺序还原（Java 语义与原作逐条一致）。

## 改了什么

| 文件 | 改动 |
|---|---|
| [THIPConfigureConfiguration.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/configuration/THIPConfigureConfiguration.java) | 恢复 `static{}` 里的原始顺序：push → 3×(comment+define) → pop → build；再加一个 `get(ConfigValue<Boolean>)` 安全读取（任何异常退回默认 true，配置再也无法炸世界） |
| 7 个刷怪判定（[OverWorldLDSXProcedure](../src/main/java/net/mcreator/tokusatsuherocompletionplan/procedures/OverWorldLDSXProcedure.java)、SphereSC、PTSX、KaijinSpawn、SpaceBeastSC、ElKBSX、PoweredKaijuSC） | 共 8 处 `ULTRAMANSERIES.get()` 改成走安全读取 |
| 31 个配方 JSON（`data/.../recipes/*.json`，见 [tools/fix_smithing_recipes.py](../tools/fix_smithing_recipes.py)） | `minecraft:smithing` 在 1.20 被拆成 `smithing_transform`/`smithing_trim`（都要模具），原作无模具写法直接解析失败 → 转成等价的 `minecraft:crafting_shapeless`（材料、产出不变；已核对这 31 条的 base 全是普通 `Item`，没有耐久/NBT 语义可丢） |

## 全量体检：同类错位只有这一处

新写的 [tools/audit_static_init.py](../tools/audit_static_init.py) 把原始 1.19.2 jar 和成品 jar 的
**每一个类的 `<clinit>` 指令序列**都解析出来对比（只比 Forge/JDK/模组自身符号，忽略会变的混淆名），
四类检查：

| 检查 | 修复前 | 修复后 |
|---|---|---|
| A 本类静态字段先读后写 | 0 | 0 |
| B 同一对象先 `build()` 后修改（本次事故同型） | **1**（就是 THIPConfigureConfiguration） | 0 |
| C 静态字段赋值顺序与原作不同 | **1** | 0 |
| D Forge API 调用序列多重集相同、顺序不同 | **1** | 0 |

成品 14905 个类全部解析成功，无第二处。详见 [static-init-audit.md](static-init-audit.md)。

## 实跑验证（真 Forge 1.20.1 服务端 + 一次性验证模组）

`testrun/` 里是真实 Forge 1.20.1-47.4.0 服务端。另写一个只用于测试的验证模组
[ProbeMod.java](../testrun/probe_src/com/blockforge/thipprobe/ProbeMod.java)：开服完成后拿真实 `ServerLevel`
把崩溃栈那条路径整条跑一遍（配置读取 → 7 个刷怪判定 → `SpawnPlacements.checkSpawnRules`，就是日志里那帧
`m_217074_` → 再遍历全模组注册过的刷怪谓词逐个实跑）。
原作者的专用服务端 IP 白名单会拦自建服（单人游戏走 `在本地启动` 分支不受影响），
所以测试用的 jar 副本只替换了 `BigBangAttackProcedure` 这一个类，**交付的 dist jar 里没有这个替身**。

### 修复前（`boot-before-config-fix.log`）

```
[PROBE] !! 配置类读取失败: java.lang.NullPointerException: Cannot get config value before spec is built
[PROBE] !!  OverWorldLDSXProcedure 抛 NullPointerException: Cannot get config value before spec is built
[PROBE]   >>> 谓词实跑 = java.lang.NullPointerException: Cannot get config value before spec is built
[PROBE] !!  checkSpawnRules 抛 java.lang.NullPointerException: Cannot get config value before spec is built
[PROBE]   全模组刷怪谓词：跑通 27 个，抛异常 48 个
```

### 修复后（`boot-after-config-fix.log`）

```
[PROBE]   ULTRAMANSERIES.get() = true
[PROBE]   KAMENRIDERSERIES.get() = true
[PROBE]   SUPERSENTAISERIES.get() = true
[PROBE]   OverWorldLDSXProcedure -> false / SphereSCProcedure -> true / ElKBSXProcedure -> true ...
[PROBE]   >>> SpawnPlacements.checkSpawnRules = false（未抛异常）
[PROBE]   全模组刷怪谓词：跑通 75 个，抛异常 0 个
[12:11:24] [Server thread/INFO] DedicatedServer: Done (2.553s)!
```

- 开服日志 `/ERROR` 从 **32 条 → 1 条**（剩下的 1 条是 `server.properties` 里
  `generator-settings={}` 配平 worlds 的提示，与模组无关）；31 条锻造配方解析错误全部消失
- 无 `Registry loading errors`、无 `Failed to load datapacks`、无 `Exception ticking world`，未产生 crash-report
- 四个维度照常建服并保存：`minecraft:overworld`、`the_nether`、`tokusatsu_hero_completion_plan:mars`、`the_end`

## 打 jar 的方式

`mc_build` 这一轮跑不了，三次都失败在环境的内存上、而不是代码上（同一份源码上一轮就是这么出的包）：

1. `javac 执行失败（退出码 -9）`（被 OOM killer 杀掉，Gradle 配的是 3584m 分叉堆）×2
2. `Error occurred during initialization of VM / GC triggered before VM initialization completed.
   Try increasing NewSize, current value 1331K`（JVM 连启动内存都拿不到）

所以改用工程内既有的低内存流水线，产物等价（同样过 FART 反解成 SRG、同样带 AT/资源）：

```
python3 tools/cc.py  --batch 120 --xmx 1100m --javac /opt/jdks/java-17/bin/javac   # 62 批，0 错误
python3 tools/pkg.py                                                               # 合并 + 资源 + FART 反解成 SRG
```

成品 jar 与修复前条目一一对齐（22389 → 22390，唯一差异是多一个目录条目），14905 个类。

## 与本轮无关但顺带核对的噪音

`mc_check` 报的 607 条「注册物品没有物品模型」不是移植引入的：原作 1.19.2 jar 与成品 jar 的
`assets/tokusatsu_hero_completion_plan/models/item/` 完全一致（各 3059 个，同名集合零差异），
这些物品在原版里也是走方块模型/其他路径，装进游戏的表现与原作相同。

用户日志里另外两类噪音同样与崩溃无关：
`Error loading class: net/fabricmc/fabric/...`（别的模组带了 Fabric 专用 mixin，Forge 上必然找不到）、
`Unknown recipe category: .../butchery:xxx`（Butchery 模组的配方书分类，其中只有 1 条是本模组的
JEI 展示型配方 `light_power_h`，属于「配方书分类名未知」的无害告警）。
