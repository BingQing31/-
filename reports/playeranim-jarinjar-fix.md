# 缺失 Player Animator 导致进不去游戏 —— 改为把前置内嵌（jar-in-jar）

## 用户报的现象
「换了个除前置外的单 mod 环境」直接崩在模组加载阶段：

```
java.lang.NoClassDefFoundError: dev/kosmx/playerAnim/api/layered/IAnimation
  at net.minecraftforge.fml.javafmlmod.AutomaticEventSubscriber.inject(...)
  at net.minecraftforge.fml.javafmlmod.FMLModContainer.constructMod(...)
```
模组列表里只有 `client / tokusatsu_hero_completion_plan / terrablender / forge / geckolib`，没有 Player Animator。

## 根因（两句话）
1. 变身后的玩家技能动作走的是 **Player Animator**（`dev.kosmx.playerAnim`，作者 Kosm，模组 id `playeranimator`）——原版 THIP 6.5.2 的 1.19.2 `mods.toml` 里它就是 `mandatory=true`；移植时我们把它写成了 `mandatory=false`，于是 Forge 放行、模组开始构造。
2. `procedures/SetupAnimationsProcedure` 带 `@Mod.EventBusSubscriber(bus = MOD)`，Forge 在 CONSTRUCT 阶段用反射加载它，这个类的签名里直接引用 `IAnimation / ModifierLayer / PlayerAnimationFactory`；缺 Player Animator → `NoClassDefFoundError` → 整个模组加载失败（后面那一屏 `Cowardly refusing to send event ... to a broken mod state` 都是连带的，不是独立问题）。

## 修法：把 Player Animator 按 jar-in-jar 内嵌进我们的 jar
用户不必再单独找、单独装这个前置。

- 内嵌文件：`libs/player-animation-lib-forge-1.0.2-rc1.1.20.jar`（Forge 1.20.1 官方发布版，SRG 名，181 KB，**逐字节未改**，md5 `46f8554181d4d240075ea4919d01fd01`）。
- 位置与清单：`META-INF/jars/player-animation-lib-forge-1.0.2-rc1+1.20.jar` + `META-INF/jarjar/metadata.json`（Forge 1.17+ 的新格式，字段照 GeckoLib 4.8.5 内嵌 mclib 的那份抄：`identifier / version{range,artifactVersion} / path / isObfuscated`）。
- 许可：Player Animator 是 **MIT**（其自身 `mods.toml` 里 `license = "MIT"`），随包附 `META-INF/jarjar/PLAYERANIMATOR-LICENSE.txt` 出处与声明。
- `mods.toml`：`playeranimator` 改回 `mandatory=true`（跟原作者一致）。万一内嵌那份被人为删掉，Forge 会显示「缺少前置」而不是抛一屏 Java 堆栈。
- 打包实现：[tools/pkg.py](../tools/pkg.py) 新增 `embed_nested()`，在 FART reobf **之后**追加内嵌条目（内嵌 jar 本身已是生产映射，不参与反混淆）。

## 内嵌模组的 mixin 到底会不会生效？——做了实机探针
这是这个方案唯一的真风险点（Player Animator 的变形/动作全靠 client mixin），所以单独验证：

- 探针：[testrun/jij_src/](../testrun/jij_src) + [testrun/jij_build.py](../testrun/jij_build.py) + [testrun/jij_probe.sh](../testrun/jij_probe.sh)
  - `guest`：一个带 `MixinConfigs` 清单属性的小模组，mixin 配置插件的 `onLoad()` 会写标记文件，另有一个注入 `DedicatedServer.initServer` 的 mixin 证明真的被应用；
  - `host`：把 `guest` 放进 `META-INF/jars/` + 写 `metadata.json`。
- 结果（真实 Forge 1.20.1-47.4.0 服务端）：

| 安装方式 | 标记文件 | 结论 |
| --- | --- | --- |
| guest 独立放 mods/（对照组） | onload + applied + mod-constructed | 探针有效 |
| guest 内嵌在 host 里 | onload + applied + mod-constructed | **内嵌模组的 mixin 会被发现、注册并注入** |
| 内嵌 + 外部同装 | 同上，日志 `Attempted to select a dependency jar for JarJar which was passed in as source` | 外部那份优先，内嵌自动跳过，不冲突不重复 |

第三行用真成品也复跑了一遍（[reports/boot-minenv-dup.log](boot-minenv-dup.log)）：`Done (3.160s)!`，无异常。

## 成品验证
`mods/ = 本模组 + geckolib`（**不放** Player Animator）：

| 检查项 | 结果 |
| --- | --- |
| JarInJar 拉起内嵌前置 | ✅ `Found 2 dependencies adding them to mods collection`（1 = GeckoLib 自带的 mclib，1 = 我们内嵌的 playeranimator） |
| 找不到类 | ✅ `NoClassDefFound / ClassNotFoundException / Failed to register automatic subscribers` 共 **0** 条 |
| 模组真的在跑 | ✅ `Loaded 9 recipes`、`Loaded 1271 advancements`、`dimensions/tokusatsu_hero_completion_plan/mars` 生成、关服时 `Saving chunks ... tokusatsu_hero_completion_plan:mars` |
| 开服 | ✅ `Done (2.725s)!`（之后是原作者的**专用服务端 IP 白名单**报错 `非法IP: ...`，单人/局域网不受影响，与本次修复无关） |
| 相对上一版 | ✅ 22397 → 22400 条目，**零丢失**，只多 3 条（内嵌 jar、metadata、许可） |

日志：[reports/boot-minenv.log](boot-minenv.log)

## 顺手记一条编译环境的坑（别再踩）
`build/` 是空的，要重编 7416 个源文件。默认 PATH 上的 `javac` 是 **21.0.11**，在 `b040/b035/b043` 这几批稳定失败：

```
An exception has occurred in the compiler (21.0.11)
java.lang.AssertionError
  at com.sun.tools.javac.comp.DeferredAttr.attribSpeculative(DeferredAttr.java:522)
```
（javac 退出码 3/4，约 500 秒后死掉，看着像 OOM 但其实不是。）
改用工程目标 JDK：`--javac /opt/jdks/java-17/bin/javac` → 62/62 一次通过、0 错误。

同时修了 [tools/cc.py](../tools/cc.py) 一个隐患：原来只在「检测到 OOM」时才中止，`rc != 0` 的批会被打上 `.ok` 标记，后续批次会拿半成品 class 继续编。现在 `rc != 0` 一律不标记完成并退出。

## 现在的安装要求（对外口径）
- Forge 1.20.1（47.x）
- **只需要再装 GeckoLib 4.4+**；Player Animator 已经在 jar 里，自己再装一份也不会冲突（用你的那份）。
- TerraBlender **不是**本模组前置（代码和资源里都没用到），可留可删。
- JEI 可选（配方书分类，不装不影响游戏）。

## 还留着的东西
- 上一轮的变身后渲染自检 `[THIP-DIAG]` 仍在包里（只写日志、不改渲染）。等用户确认变身模型正常后移除。
