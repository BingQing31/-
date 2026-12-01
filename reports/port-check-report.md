# THIP 6.5.2 → Forge 1.20.1 移植 · 成品自检日志

- 体检时间：对 `dist/tokusatsu_hero_completion_plan-6.5.2.jar`（335.6 MB，22386 条目）本体检
- 体检对象就是你要装的那个 jar：所有 class 都从 jar 里解出来直接量，不看中间产物
- 源码最新改动 05:59，jar 打包 06:08 → **jar 与当前源码一致，不需要重打**

## 结论速览

| # | 检查项 | 结果 |
|---|--------|------|
| 1 | 19 个「被反编译写空」的怪物外观模型 | 与原作字节码**逐条一致**，0 不一致 |
| 2 | 全模组 14681 个类 / 71467 个方法的规模比对 | **没有其他方法被写空**（0 个） |
| 3 | 成品里比原作少的 19 个类 | 全 jar **零引用**，是 1.19.2 的旧写法残留，安全 |
| 4 | 模型贴图 → 图集覆盖 | 1169 种引用 **100% 覆盖**，0 缺失 |
| 5 | mods.toml / AT / class 版本 / 反射代号 | 全部正常 |

## 1. 模型核对（上次崩溃的直接原因）

原始 1.19.2 jar 的 `createBodyLayer()` 和成品 jar 里的同名方法各走一遍字节码直译器，
把语句序列规范化后逐条比对。结果：

```
一致 19，不一致 0，缺产物 0
ModelDark_Lucifer_II 319 句 / ModelDemonzoa 908 句 / ModelEvil_God_Gatanothor 632 句
ModelYamata_no_Orochi 548 句 / ModelNEO_U_Killersaurus 627 句 ...（完整见 verify-shipped-jar.log）
```

补充一条：`ModelZetton_Ⅱ` 上一轮被工具误报成「编译产物缺失」——原因不是 jar 有问题，
而是这个类名里带罗马数字 `Ⅱ`(U+2161)，`unzip` 按 cp437 解码把文件名写成了乱码。
改用 Python 按 zip 的 UTF-8 标志解压后，它同样**逐条一致（56 句）**；成品 jar 里的
条目名和 `this_class` 都正确保留了 `ModelZetton_Ⅱ`，运行时能正常加载。

命令：`python3 tools/verify_models.py <解压出的 class 目录>`

## 2. 全量「方法有没有被写空」体检

上次崩在 `Can't find part body`，根因是反编译工具遇到超大方法会放弃、输出空壳。
只查模型类不够，所以这次把**整个模组**都比了一遍：新方法按 opcode 数指令条数，
统计每个类里「≥25 条指令」的方法个数，与原作对比。

- 方法名一一对齐不可行：lambda 的名字（`lambda$execute$1`/`$2`）是编译器按出现顺序编的，
  移植时增删一行就整体错位 → 所以用「与名字无关」的按类计数口径。
- 结果：**原始类 14681、成品类 14905；比对方法 71467 个；疑似被写空的类 0。**

命令：`python3 tools/audit_bodies.py`（日志：audit-bodies.log）

## 3. 成品中缺的 19 个类

```
init/TokusatsuHeroCompletionPlanModGeckoLibArmors   ← 1.19.2 GeckoLib 3 的护甲渲染类
init/TokusatsuHeroCompletionPlanModTabs$1 .. $18    ← 1.19.2 创造标签页的匿名内部类
```

在成品 jar 的全部 14905 个类的常量池里搜过：**零引用**，不会 `NoClassDefFoundError`。
1.20.1 侧对应的是 GeckoLib 4.8.5 的新接口和新的 `CreativeModeTab` 注册写法；
成品里多出的 243 个类则是移植代码自己的匿名内部类（`*Item$2` 等），属正常。

## 4. 贴图与图集（上次刷屏的 Missing textures）

1.19.4 之后图集改成数据驱动，模组自建的 `textures/items`、`textures/blocks` 目录不再自动进图集，
必须逐条声明。已生成 `assets/minecraft/atlases/blocks.json`：

```
图集 single 条目 1169（其中别名 2）
模型引用的本模组贴图 1169 种，共 3000 处引用
未被图集覆盖的引用 0 种
```

两个「别名条目」是故意的：作者把模型贴图写成 `items/utrabadge`、`stirum_brace`
（原作里就写错了，文件名实际是 `items/ultrabadge.png`、`items/stirum_brace.png`），
用图集的 `sprite` 字段把旧名字指到真实贴图上，避免这两件物品显示紫黑格。

命令：`python3 tools/audit_textures.py`（日志：audit-textures.log）

## 5. 元数据与硬编码符号

- `mods.toml`：无残留 `${}` 占位符；`loaderVersion=[47,)`、`minecraft=[1.20.1]`、
  `geckolib=[4.4,)`(必装)、`playeranimator`/`jei`(可选)。
- `accesstransformer.cfg`：16 条有效条目 = 1 条类级 + 2 条构造器（两边同名）+ 13 条 SRG 成员；
  13 条逐个查 1.20.1 映射，**命中 13、未命中 0**（第一次脚本报「全未命中」是我把映射键写成了
  `.` 分隔，TSRG 实际用 `/` 分隔、方法名还带描述符，重做后归零）。
- class 版本：14905 个类全是 61（Java 17），没有混入更高版本。
- zip 重名条目 0；`pack.mcmeta`、`logo.png` 齐。
- 源码里写死的反射代号只有 1 处：`AnimUtils` 用 `f_115291_` 取
  `LivingEntityRenderer.layers` —— 查过 1.20.1 映射，`f_115291_` 仍是 `layers`，没变。
- 代码里硬编码的贴图路径（护甲 `getArmorTexture`、GeckoLib 贴图等）共 543 种，
  **找不到文件的 0 种**；护甲只有 `blank___layer_1.png` / `blank___layer_2.png` 两张，
  与代码引用一致（护甲外观由 GeckoLib 动画负责，护甲贴图本身是「空白」占位）。

## 还没验证的（必须真开游戏才知道）

1. 渲染阶段：怪物实际生成出来长什么样、动画对不对（`Can't find part body` 这类只有进游戏能看到）。
2. 世界生成：生物群系/矿石那几条 AT 生效后的地形表现。
3. 与其他模组的交互：JEI 配方页、GeckoLib 4 的动画事件。

## 如果还崩，请发这两份日志

- `.minecraft/crash-reports/` 里**最新**的 `crash-*.txt`（看最底下的 `Caused by`）
- `.minecraft/logs/latest.log`（进不去主界面就发 `logs/` 里日期最新的那份）

拖进对话即可，不用截图、不用手打。

## 原始日志文件

- `verify-shipped-jar.log` —— 19 个模型逐条比对
- `audit-bodies.log` —— 全量方法规模比对
- `audit-textures.log` —— 贴图/图集覆盖

## 本轮新增的工具（不参与打包，只是自检用）

- `tools/audit_bodies.py` —— 纯 Python 解析 class：按 opcode 数指令，按类比对方法规模，找「被写空的方法」
- `tools/audit_textures.py` —— 模型贴图引用 ↔ 图集条目 双向核对

`tools/verify_models.py` 保持原样，但**核对目标从中间产物改成了成品 jar 里的 class**，
解压必须走 Python（`zipfile` 认 UTF-8 标志），不能用 `unzip`（会把 `Ⅱ` 这类非 ASCII 类名写坏）。

