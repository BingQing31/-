# 真实 Forge 1.20.1 服务端开服验证（第 3 轮 / 透明人修复版）

被测产物：`build/pkg/prod.jar`（= `dist/tokusatsu_hero_completion_plan-6.5.2.jar`，md5 `2d0f355361ffe7a047c5c18eafa25575`）
副本：`testrun/make_test_copy.py` 生成的 `testrun/prod-under-test.jar`（只把会联网的 BigBangAttackProcedure 换成桩，其余字节码相同）
启动：`testrun/boot_probe.sh` → Forge 47.4.0 专用服务端，ModLauncher 10.0.9，JDK 17.0.19
日志：`reports/boot-round3b.log`（66 行）

## 结果
| 检查项 | 结果 |
| --- | --- |
| 模组是否加载 | ✅ `Saving chunks for level .../tokusatsu_hero_completion_plan:mars`、`testrun/w-r3b/dimensions/tokusatsu_hero_completion_plan/mars` 已生成 |
| 开服是否成功 | ✅ `Done (2.550s)!`，正常 stop 关服、四个维度全部保存 |
| ERROR 行数 | 1（`DedicatedServerProperties: No key layers` —— 自建 server.properties 的老问题，与模组无关，上一版基线同样只有这 1 条） |
| 配方 / 进度 | `Loaded 9 recipes` / `Loaded 1271 advancements`，与上一轮已验收基线完全一致；无 `Failed to load recipe`、无 `Parsing error` |
| 异常/堆栈 | 0（无 Exception、无 GeckoLibException） |
| `[THIP-DIAG]` | 未出现，符合预期：自检类标注 `Dist.CLIENT`，专用服务端不注册；且服务端无玩家穿盔甲 |

## 一次踩坑记录（重要，避免误判）
第一次跑（`reports/boot-round3.log`）日志里**完全没有模组痕迹**：serverconfig 只有 `forge-server.toml`、没有 mars 维度、`Loaded 7 recipes`。
原因：`boot_probe.sh` 开头 `cd "$(dirname "$0")"`，我却传了相对路径 `testrun/prod-under-test.jar`，
`cp` 源找不到；脚本用 `set -u` 而非 `set -e`，于是继续用「只有 GeckoLib + Player Animator」的空服开服了。
→ 必须传绝对路径。第二次（boot-round3b.log）才是真实结果。
判断模组是否真的加载，看两点：`dimensions/tokusatsu_hero_completion_plan/mars` 目录 + `Loaded 9 recipes`（空服是 7）。
