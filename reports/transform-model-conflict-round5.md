# 变身后透明人：latest-3.log 复核与探针升级（第 5 轮）

## 0. 先说结论

用户传上来的 `latest-3.log` 是**上一版 jar（11-25 06:09 那次构建）**跑出来的，
不是第 4 轮加了「第三人称帧计数 + mixin 嫌疑扫描」的那版（那版当时没编完，
`build/` 是空的）。证据：日志里是旧措辞 `② … 渲染器压根没接上`，
当前源码里已改成 `→ 这一层根本没跑到`；整份日志没有一条 `⑥/⑦` 场合统计。

**这份日志推翻了第 4 轮"dragonminez 整条掐掉玩家渲染"的定性。** 它反而证明：
在同一个人、同一套模组（dragonminez 在场）下，我们的 GeckoLib 盔甲渲染器
**确实被调用过**，并且模型、骨骼、贴图、渲染管线全部自检正常：

```
20:00:59.046 ★刚换上 sun_wukong_victorious_fighting_buddha_* || 隐身效果=false
             ② …_leggings@LEGS 这段时间渲染 3 次
             ③   顶层骨骼 7 根 / 方块 200 个 / 当前可见骨骼 41 根 → 这一部位正常
             ④   动画控制器: 已注册 [controller, procedureController]
             ⑤   anim=…(有) geo=…(有) tex=…(有)
20:01:01.049 每2秒 … || 隐身效果=true || isInvisible=true
             ② …_leggings@LEGS 渲染 9 次 / chestplate 9 次 / boots 6 次  ← 隐身状态下照样画
```

同一份日志里 `隐身效果=true / isInvisible=true` 既出现过「渲染 9 次」也出现过「渲染 0 次」
→ **隐身本身不是闸门**（已用反编译核对：`HumanoidArmorLayer#render/renderArmorPiece`、
`LivingEntityRenderer#render`、`EntityRenderDispatcher#render`、`LevelRenderer` 里
对 `isInvisible()` 的引用只有影子和碰撞箱两处，盔甲层链路一次都没有）。

## 1. 那 0 次到底说明什么？——旧探针有致命歧义

旧版只数"盔甲渲染器被调用几次"，但有三种情况都会是 0，分不清：

| 情况 | 原版行为 | 是否 bug |
| --- | --- | --- |
| 视角在第一人称 | `LevelRenderer#renderEntities` 里 `entity != cameraEntity \|\| camera.isDetached()` —— 第一人称**根本不画本地玩家**，盔甲层必然 0 次 | 否，正常 |
| 停在加载/暂停界面 | 世界不出帧，0 次 | 否 |
| 玩家渲染真被别的模组掐掉 | 0 次 | 是 |

而且日志里"画到的那几次"数值只有 1/3/9，**不是每帧都画**（第三人称正常应是每帧一次）。
结合这台机器的情况：

```
19:57:57  GL info: Intel(R) HD Graphics 5500 … Build 20.19.15.4835   ← 核显
20:00:19  Starting JEI took 12.69 seconds                            ← 进世界后渲染线程被占用 12.7s
20:00:26  Can't keep up! Is the server overloaded? Running 4217ms or 84 ticks behind
```

**2 秒采样窗口里可能一帧都没出**，那"0 次"就是采样假象。这是本轮最重要的方法论修正：
上一轮我拿"47 次全 0"当铁证，其中相当一部分窗口很可能压根没渲染过帧。

## 2. 本轮做了什么

### 2.1 探针升级（`client/RenderChainProbe.java`）

1. **每次盔甲渲染记录场合**：`renderer.getCurrentEntity() == mc.player` 判是不是本玩家；
   `mc.screen != null` → 背包/GUI；`options.getCameraType()` → 第一/第三人称。
   汇总成 `⑦ 盔甲渲染的场合分布：本体(世界内第三人称) N / 背包人偶 N / 第一人称 N / 别的实体 N`。
   （背包界面会画玩家纸娃娃，也会调用我们的盔甲渲染器 —— 以前会把这种算成"渲染正常"。）
2. **每次渲染附位姿快照**：`② … 位姿=缩放=1.000 平移=(x,y,z)`
   —— 万一是"画了但画在别处/缩放 0"，这一行直接暴露。
3. **窗口长度自适应**：`.entry` 阶段帧数为 0 时不急着下结论，最多攒到 15 秒再报，
   并在核显卡顿期间打 `⑧ … 世界一帧都没画出来 → 本次判定不作数`。
4. **判定树改编号 ⑧**，并区分"全第一人称"和"根本没出帧"两种不作数；第三人称帧 < 3 时提示样本太少。
5. `HITS` 非空但 `本体(世界内第三人称)` 为 0 时也进判定树 —— 只画了背包纸娃娃等于没画。

### 2.2 顺带修掉两条我们自己的启动报错（与变身无关，但确实是 bug）

```
Failed to load model tokusatsu_hero_completion_plan:models/custom/hoshikirimaru.json
  net.minecraft.ResourceLocationException: Non [a-z0-9/._-] character in path of location: minecraft:Hoshikirimaru
Failed to load model tokusatsu_hero_completion_plan:models/custom/ultrakey.json
  com.google.gson.JsonParseException: Invalid rotation -6.0 found, only -45/-22.5/0/22.5/45 allowed
```

`models/custom/` 里 154 个文件全是 Blockbench 导出残留（全工程无任何引用，但 ModelBakery
会加载 `models/` 下每个 json）。已修：

- `hoshikirimaru.json`：`"parent": "Hoshikirimaru"`（大写、非法路径）删除，并补 `#0` 贴图绑定；
- `ultrakey.json`：23 处原版不支持的自由角度就近夹到 ±45/±22.5/0，补 `#1` 贴图绑定；
- 全目录复检：非法 parent 0 处、非法角度 0 处。

### 2.3 构建与发布

- 分批 javac（62 批）+ FART official→SRG 重映射 + jarjar 内嵌 Player Animator；
  改过探针后删掉 `build/ccout/b000.ok` 只重编该批，其余复用。
- 发布包已确认：新探针字符串、`RenderHijackScanner.class`、修好的两个 json、
  `META-INF/jars/player-animation-lib-forge-1.0.2-rc1+1.20.jar` 都在。

## 3. dragonminez 的复核（仍未结案）

第 4 轮从 Modrinth 按 HTTP Range 抽到 `com/dragonminez/mixin/client/PlayerRendererMixin`
确实是 `@At("HEAD") + cancellable + ci.cancel()`，但本轮日志证明它**没有把我们的渲染全掐掉**。
两种可能：

1. `DMZRendererCache.getRenderer(player)` 实际会返回 null（上一版对 `createRenderer`
   "任何入参都返回渲染器"的反编译判读可能过宽），只在某些时刻接管；
2. 我们的渲染被掐与被放行的时段，跟本模组无关，是别的原因（帧/视角）。

本轮想把 `DMZPlayerRenderer` / `DMZPlayerArmorLayer`（它自带玩家盔甲层，
若它加了 `HumanoidArmorLayer`，被接管时我们的模型仍会显示）拉下来核对，
但整包 78 MB 下载只有 ~7 KB/s、Range 抽取也频繁超时，没跑完，已记为待办。

## 4. 用户下一次怎么测（一次就能定性）

1. 换上本轮 jar（同一个人、同一套模组，不要删模组）；
2. 进世界 → 变身 → **按一次 F5 切到第三人称，站着别动、不要开背包、不要按 ESC**，数 10 秒；
3. 把 `logs/latest.log` 里 `[THIP-DIAG]` 那几行发回来。

看到的关键行：
- `⑦ … 本体(世界内第三人称) 0 次` + `⑧【结论 A】` → 上游 mixin 掐掉，同时会给嫌疑模组名单；
- `⑧【结论 B】` → 有模组在 Forge 事件层取消玩家渲染；
- `⑧【结论 C】` → 逐件打印每件盔甲的 `IClientItemExtensions` 实现类，看 GeckoLib 钩子是否被顶掉；
- `② … 渲染 N 次 … 位姿=缩放=…` → 若 N>0 但仍看不见，位姿行会直接指出画飞了还是缩成 0。

## 5. 复现命令

```bash
# 只读远程 jar 里的单个 class（整包下载在这台容器里太慢）
python3 tools/rangezip.py <jar-url> <size> list "Renderer|render"
python3 tools/rangezip.py <jar-url> <size> cat "com/dragonminez/client/render/DMZPlayerRenderer.class" > /tmp/x.class

# 本地：分批编译 + 重映射打包（改过代码要删对应批次 .ok）
rm -f build/ccout/b000.ok && bash tools/build_and_pkg.sh
cp build/pkg/prod.jar dist/tokusatsu_hero_completion_plan-6.5.2.jar

# 原版渲染链路核查（映射后 official 命名 jar）
J=/data/mc-api-catalog/targets/1.20.1-forge-d782fb864c08/jars/8a73e1cb8a50-forge-1.20.1-47.4.0_mapped_official_1.20.1.jar
unzip -o -q "$J" 'net/minecraft/client/renderer/entity/layers/HumanoidArmorLayer.class' -d /tmp/vanilladec/cls
java -jar vendor/vineflower.jar /tmp/vanilladec/cls /tmp/vanilladec/van_out
```
