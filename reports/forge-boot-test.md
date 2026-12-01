# THIP 6.5.2 · 1.20.1 —— 真跑验证与启动崩溃修复

这一轮不再靠静态比对了：在本容器里装了一套**真实的 Forge 1.20.1 服务端**，把成品 jar 装进去实际开服，
拿到了真正的报错并修好、复测通过。

## 环境

- Forge 1.20.1-**47.4.0**（官方安装器 `--installServer`）+ Java 17（Temurin 17.0.19）
- 依赖：GeckoLib 4.8.5、Player Animator 1.0.2-rc1.1.20
- JEI 在 1.20.1 需要新前置 `mezz_config`，本模组对 JEI 是**可选依赖**，测试时未装
- 测试工程目录：`testrun/`（已加进 `.gitignore`，不参与打包；服务端与 libraries 保留，下轮可直接复跑）

## 修复前：进不去世界的直接原因

开服日志（`reports/boot-fail-before-fix.log`）：

```
[main/ERROR] [minecraft/RegistryDataLoader]: Registry loading errors:
> Errors in registry minecraft:root:
>> Errors in element minecraft:worldgen/biome:
java.lang.IllegalStateException: Unbound values in registry
  ResourceKey[minecraft:root / minecraft:worldgen/biome]:
  [tokusatsu_hero_completion_plan:mar_plains_two,
   tokusatsu_hero_completion_plan:mars_mountains,
   tokusatsu_hero_completion_plan:mars_plains]
    at net.minecraft.core.MappedRegistry(MappedRegistry.java:331)
    at net.minecraft.resources.RegistryDataLoader
[main/WARN] [minecraft/Main]: Failed to load datapacks, can't proceed with server load.
```

### 原因

`worldgen/biome` 从 1.18.2 起就是**数据包注册表**：条目必须由 `data/<命名空间>/worldgen/biome/<id>.json` 提供。
原作是 MCreator 在 1.19.2 生成的，生物群系用 **Java 代码**注册（`TokusatsuHeroCompletionPlanModBiomes`
里三个 `REGISTRY.register(...)`），jar 里**没有任何 biome JSON**（已核对：原作 1.19.2 jar 的 data 目录同样没有）。

移植到 1.20.1 后：代码注册仍然会生成这 3 个 ID 的 Holder 引用（`dimension/mars.json` 的 multi_noise
生物群系源、3 个 `forge/biome_modifier`、`surface_rule` 的 `biome_is` 都按 ID 引用它们），
但注册表加载完没有任何 JSON 把这些 Holder 绑定到实际生物群系对象上 → 判定「Unbound values」→
整个注册表加载失败 → 数据包加载失败 → 世界进不去。

客户端单人游戏走的是同一条注册表加载路径（集成服务端），所以症状就是「直接进不去」。

### 修复

按原 Java 代码里 `createBiome()` 的**逐项数值**补上 3 个数据包 JSON（不改任何 Java）：

| 文件 | 内容来源 |
|---|---|
| `data/tokusatsu_hero_completion_plan/worldgen/biome/mars_plains.json` | `MarsPlainsBiome.createBiome()` |
| `data/tokusatsu_hero_completion_plan/worldgen/biome/mars_mountains.json` | `MarsMountainsBiome.createBiome()` |
| `data/tokusatsu_hero_completion_plan/worldgen/biome/mar_plains_two.json` | `MarPlainsTwoBiome.createBiome()` |

数值与代码一一对应：

- `has_precipitation: false`、`temperature: 0.5`、`downfall: 0.0`
- `fog/sky = -2595328`、`water = 4159204`、`water_fog = 329011`、`grass = 9470285`、`foliage = 10387789`
- 刷怪（monster 类别，权重/群组大小按代码顺序）：
  - `mars_plains`：sphere 5(5-9)、darambia 4(1-2)、neo_darambia 7(1-2)
  - `mars_mountains`：sphere 5(4-6)、neo_darambia 4(1-2)、darambia 7(1-2)
  - `mar_plains_two`：sphere 5(5-9)、neo_darambia 4(1-2)、darambia 7(1-2)
- `features: []`、`carvers: {}`、`spawn_costs: {}`（原代码用 `EmptyHolderGetter`，不带世界生成特征）

字段写法参照官方 1.20.1 版 THIP（`vendor/thip-evo-1.20.1.jar` 里的 `data/thip/worldgen/biome/*.json`），
确认 1.20.1 的 `has_precipitation`、类别名 `axolotls`、负数颜色都按这种写法解析。

Java 侧**保持原样**（代码注册 + JSON 并存）：实测这一组合能正常开服，改动面最小。

## 修复后：实跑结果

`reports/boot-ok-after-fix.log`（335 MB 成品 jar + GeckoLib + Player Animator）：

```
[Server thread/INFO] [minecraft/DedicatedServer]: Done (3.036s)! For help, type "help"
```

- `Registry loading errors` **0 条**，`Failed to load datapacks` **0 条**
- 全日志 `ERROR` **0 条**，未生成任何 `crash-reports/`
- 四个维度全部正常建服并保存：`minecraft:overworld`、`minecraft:the_nether`、
  `tokusatsu_hero_completion_plan:mars`、`minecraft:the_end`

### 成品一致性校验

对「上一版成品」与「这一版成品」做逐条目 CRC 比对：

```
旧条目 22386 → 新条目 22389
新增 3：三个 biome JSON
删除 0
内容变化的条目 0
class 数：14905（未变）
```

即：除了这次补的 3 个数据文件，其余字节与上一版完全相同。

## 顺带发现：原作者的服务器 IP 白名单（模组本身的设计，不是移植缺陷）

`procedures/BigBangAttackProcedure.java` 在 `ServerStartingEvent` 上做联网校验：
读 `https://ipinfo.io/ip` 得到公网 IP，与写死的 11 条白名单比对，不在表里就抛异常让服务端崩溃：

```
Caused by: java.lang.RuntimeException: 非法IP: <你的IP>:25565
  本模组暂时停更,请不要联系我们进行添加白名单,这段时间中，请使用局域网进行联机
```

- **单人游戏不受影响**：走 `IntegratedServer` 分支，只打印「在本地启动」。
- **局域网/大厅联机不受影响**：非专用服务端不触发这段校验。
- **只有自建/租用专用服务端**会被这道白名单拦住 —— 这是原作者刻意关掉的。
  上面那份「修复后」日志是用测试专用包（把白名单里一条 19 字符的 IP 换成本机公网 IP，
  纯字节等长替换，交付包里没有这个改动）跑出来的，目的是越过这道拦截、把开服之后的启动流程全部验一遍。

需要的话可以把这段白名单彻底改成可配置（默认放行），下一轮做。

## 关于「代码重写一遍」

调研过规模后不建议走这条路：`src/main/java` 共 **7415 个文件 / 14905 个类**
（3269 procedures、1865 item、1300 client、745 entity、123 potion…），
资源侧 6729 个文件与原作**逐条对齐、零缺失**，代码侧上一轮也验过没有方法被写空。
这次崩溃属于**版本语义差异**（生物群系注册表化），不是代码质量问题 ——
补 3 个 JSON 就解决了，重写 7415 个文件只会把已经验证过的东西重新推回未知状态。

## 平台编译器状态（需要留意）

`mc_check` / `mc_build` 这一轮连续失败，报错都在 JVM 自身启动阶段，与工程内容无关：

```
javac 执行失败（退出码 1）：Error occurred during initialization of VM
GC triggered before VM initialization completed. Try increasing NewSize, current value 1331K.
```

另有几次是 `退出码 -9`（进程被杀）。对照实验：

- 同一份 7415 源文件在终端用 javac 编译：**900 MB 堆即可编完，0 错误，产出 14905 个 class**，峰值 RSS 1.2 GB
- 期间本容器内存峰值只有 1.6 GB / 限额 6 GB，看不到 javac 进程 —— 编译器在另一个受限槽里跑，
  且未采用工程里的 `memoryMaximumSize` / `jvmArgs`（试过 3584m / 2048m / 1200m / 896m + SerialGC，报错不变）
- `build.gradle` / `gradle.properties` 已还原为上一轮成功出包的配置，未留下临时改动

因此这次成品是「上一版成品 + 3 个数据文件」直接产出的（内容变化仅这 3 个文件，已逐条 CRC 证明），
并做了实跑验证。平台编译恢复后跑一次 `mc_build`，产物内容与这个包等价。

## 工具与脚本

- `testrun/run.sh` —— 真跑服务端入口（`./run.sh nogui`），依赖已在 `testrun/libraries/`
- 复现步骤：把成品 jar 放进 `testrun/mods/`，删掉 `testrun/world`、`testrun/logs`，再跑 `run.sh nogui`
