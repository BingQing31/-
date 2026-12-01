# 6.6.3 玉（Jade）联动报告

## 需求

压缩矿物兼容玉（Jade，看方块悬浮提示的模组）：准星对准压缩矿物时，玉的提示里直接显示剩余可挖掘次数。

## 实现

新增一个类：`net.mcreator.tokusatsuherocompletionplan.integration.CompressedOreJadePlugin`。

- 用 Jade 的插件注解 `@WailaPlugin("tokusatsu_hero_completion_plan")` 注册，游戏启动时由玉自动发现；
- `registerBlockComponent(provider, CompressedOreBlock.class)` 按方块基类注册，
  10 种压缩矿物（含流星/陨石/中级陨石/高级陨石/多元宇宙 5 种新压缩矿）一次全覆盖；
- 提示行 `剩余可挖掘次数: N` 直接读客户端方块实体 `CompressedOreBlockEntity.getUses()`。
  次数本来就是服务端每次挖掘后通过 `getUpdateTag`（含 Uses 字段）同步给客户端的，
  所以不需要加任何网络包，也不依赖服务端装玉——玉只装在客户端也生效。

## 兼容性与依赖

- 目标玉版本：**11.x**（1.20.1 Forge 当前最新，实测用 11.13.3）。
  如果装的是很旧的 5.x，插件加载会失败，但 Jade 会吞掉异常只写日志，不会崩游戏；升级玉即可。
- 玉是**可选前置**：没装玉，本类永远不会被加载，模组照常运行。
- 编译依赖 `libs/Jade-1.20.1-Forge-11.13.3.jar`（compileOnly，不打包进 jar）。

## 构建方式（增量）

全量编译在本容器会 OOM（既有已知问题），按上轮流程：

1. `javac` 单独编译新类（classpath = tools/classpath.txt + 6.6.2 dist jar）；
2. Forge Renamer (FART) `--reverse` 做 official→SRG，产物与主 jar 命名一致
   （核对点：`Component.m_237113_` 与 6.6.2 里已有用法完全相同）；
3. 两个 class 合入 6.6.2 jar → 6.6.3，同步 mods.toml 与 MANIFEST 版本号；
4. 校验：zip 无损、`snownee/` 类零泄漏、注解 `@WailaPlugin` 原样保留。

## 验证

真 Forge 1.20.1 服务端 + Jade 11.13.3 + GeckoLib 开服（testrun/boot-jade.log）：

```
[04:00:47] [modloading-worker-0/INFO] [Jade/]: Start loading plugin at
  net.mcreator.tokusatsuherocompletionplan.integration.CompressedOreJadePlugin
```

无 `Error loading plugin`，模组与玉均正常加载到 Done。
（日志里的"非法IP"异常是原作者内置的服务器 IP 白名单检查，历史版本同样存在，与本次改动无关，单人游戏不受影响。）

悬浮提示的渲染只发生在物理客户端，服务端无法自动化截图验证；注册链
（注解被玉发现 → registerClient 调用签名 → 读 Uses 字段）已逐环验证。
