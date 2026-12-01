# 变身后透明人：改用「隐匿皮肤」标记效果，不再借用原版隐身（第 6 轮）

## 0. 结案：真凶是「我们借用了原版隐身」

用户自己复现出来的结论是对的，代码层面完全站得住：

- 变身的做法 = 穿上一整套 GeckoLib 盔甲 + 给自己挂**原版隐身**（`MobEffects.INVISIBILITY`）。
  挂隐身不是为了潜行，纯粹是为了让原版玩家皮肤不画，好让英雄模型不被皮肤穿出来。
- 问题是「隐身」是全服通用的信号灯。整合包里凡是判 `entity.isInvisible()` 的模组
  （龙珠 dragonminez 就是）会把自己接管的那套玩家渲染整条跳过，
  **连带 GeckoLib 盔甲那一层一起不画** → 屏幕上什么都不剩 = 透明人。
- 「刚变身的一瞬间有模型」也解释通了：隐身效果是服务端流程挂的，要等一个同步周期才落到客户端，
  那几帧隐身还没生效，盔甲层照常画，于是闪一下英雄，然后消失。

## 1. 修法：把「隐身」拆成两件事

原版隐身在渲染上其实只干一件事（已反编译 1.20.1 官方映射确认）：

```java
// LivingEntityRenderer#render
boolean flag = this.isBodyVisible(entity);            // = !entity.isInvisible()
RenderType rendertype = this.getRenderType(entity, flag, flag1, flag2);
if (rendertype != null) {
    this.model.renderToBuffer(...);                   // ← 隐身时这一步整个跳过：身体不画
}
for (RenderLayer layer : this.layers) {               // ← 盔甲层照旧跑，隐身管不着
    layer.render(...);
}
```

也就是说我们要的只是「身体模型那一次提交不画」，剩下的渲染层本来就不受隐身影响。
所以拆成两件事做：

| 原来 | 现在 |
| --- | --- |
| 服务端挂 `MobEffects.INVISIBILITY` | 服务端挂本模组自己的 `hide_skin` 标记效果 |
| 客户端顺带被隐身逻辑藏掉皮肤 | 客户端 `TransformSkinHider` 按标记把皮肤部件 `visible=false` |

### 1.1 新增标记效果 `hide_skin`

- [HideSkinMobEffect.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/potion/HideSkinMobEffect.java)：
  `MobEffectCategory.NEUTRAL`，不写 `applyEffectTick`、`isDurationEffectTick` 返回 false —— 纯信号灯，不加任何属性。
- 注册在 [TokusatsuHeroCompletionPlanModMobEffects.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/init/TokusatsuHeroCompletionPlanModMobEffects.java) 末尾：
  `HIDE_SKIN = REGISTRY.register("hide_skin", ...)`。
- 语言文件三份（en_us / zh_cn / ja_jp）各加一条 `effect.tokusatsu_hero_completion_plan.hide_skin`。

### 1.2 变身流程批量换效果（367 个文件 / 386 处）

`tools/swap_invisibility.py`（本轮内联执行）按调用形态判定：

- 变身用的形态：`new MobEffectInstance(MobEffects.INVISIBILITY, <时长>, 0, false, false)`，
  且同一个方法里有 `getItemBySlot(EquipmentSlot.*)` 的全套盔甲判定 → **换成 `HIDE_SKIN.get()`**；
  另含 `KamenThunderPlayerBuffProcedure` 退变身时的 `removeEffect(MobEffects.INVISIBILITY)` 一处。
- 怪物技能用的真隐身：`new MobEffectInstance(MobEffects.INVISIBILITY, 60/100/120/200, 0)`（三参），
  集中在 `*JNSXProcedure`（巴尔坦、奈奥达兰比尔、雷布拉德、戈尔戈莱姆、尼杰尔加）→ **一律不动**，
  那是怪物自己的隐身能力，不是给皮肤遮羞的。

改写后残留核对：全工程 `MobEffects.INVISIBILITY` 只剩 7 处怪物技能 + 探针日志 + 注释。

### 1.3 客户端隐藏器 `TransformSkinHider`

[TransformSkinHider.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/client/TransformSkinHider.java)：

- `RenderPlayerEvent.Pre` → 玩家身上有 `hide_skin` 标记时，把 `PlayerModel` 上
  head / hat / body / 双臂 / 双腿 / jacket / 两袖 / 两裤 共 12 个皮肤部件的 `visible` 取消防掉，
  存一份现场；`RenderPlayerEvent.Post` 原样还回去。
- 插入点选得刚好：`PlayerRenderer#render` 是先 `setModelProperties()`（原版在这里把部件全设成可见）
  **再**发 `RenderPlayerEvent.Pre`，然后才进 `LivingEntityRenderer#render` 画身体。
  `PlayerModel#setupAnim` / `HumanoidModel#prepareMobModel` 都不碰 `visible`，所以我们的改动能活到那一次提交。
- 斗篷（cloak）和耳朵部件故意不动 —— 隐身时代这两个也是照常画（它们由渲染层自己提交），保持一致。
- 不会把英雄模型一起藏掉：GeckoLib 的 `GeoArmorRenderer.applyBoneVisibilityBySlot` 读的是
  **原版盔甲模型**那份部件可见性（`HumanoidArmorLayer#renderArmorPiece` 里 `setPartVisibility` 设的），
  不是玩家模型的；`ModelPart#copyFrom` 只复制位姿不复制 `visible`，两条路不通。已反编译核对。
- 三道防泄漏闸门（玩家渲染器实例是同一种皮肤类型共用的，部件一旦被永久压成不可见，
  整服同皮肤的玩家都会变透明，所以这块必须做严）：
  1. `RenderPlayerEvent.Pre` 开头：同一个渲染器还压着上一帧现场就先归还，再决定要不要藏；
  2. `RenderPlayerEvent.Pre` 的 LOWEST 档 + `receiveCanceled`：别的模组把这次渲染取消了
     （取消后原版直接 return，Post 不会发）→ 在这里把现场收回；
  3. 客户端 tick 末尾兜底：还压着就还原（覆盖渲染中途抛异常那条路）。
- 所有逻辑都包在 try/catch 里：藏皮肤失败最多是皮肤穿模露出来，不能把整条渲染链带崩。

## 2. 顺带被修掉的行为差异（都是往好的方向）

| 项目 | 隐身时代 | 现在 |
| --- | --- | --- |
| 怪物是否看得见变身玩家 | 看不见（隐身自带潜行，等于白送一套偷袭能力） | 正常仇恨 |
| 地面阴影 | 没有（原版判 `isInvisible` 不画影子） | 有，模型不再"漂"在地上 |
| HUD 效果图标 | 无（`showIcon=false`） | 无（同样 `showIcon=false`） |
| 队友名牌/轮廓描边 | 受隐身影响 | 正常 |
| 别的模组判隐身掐渲染 | 会（本次事故） | 不再触发 |

## 3. 探针口径更新

[RenderChainProbe.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/client/RenderChainProbe.java)
第 ① 行改成同时打三个信号，方便一眼看出是哪一类问题：

```
★刚换上 穿着: HEAD=... CHEST=... || 隐匿皮肤标记=true（藏皮肤 61 帧） || 隐身效果=false || isInvisible=false
```

- `隐匿皮肤标记=true` + `藏皮肤 N 帧`（N>0）→ 我们的隐藏器在正常工作；
- `隐匿皮肤标记=false` 但盔甲已穿齐 → 服务端流程没跑（效果没挂上），皮肤会穿模，但**模型不会消失**；
- 出现 `注意: 有一次渲染没走到归还那步` → 有别的模组在玩家渲染中途抛异常，已兜底还原。

## 4. 构建与验证

| 检查 | 结果 |
| --- | --- |
| 分批 javac | 62 批 / 7419 个源文件 / **0 error**（`reports/cc-round1.log`、`reports/cc-round6b.log`） |
| FART official→SRG 重映射 + 内嵌 Player Animator | 成功，成品 335.8 MB |
| 成品里 hide_skin 已注册 | `TokusatsuHeroCompletionPlanModMobEffects.class` 常量池含 `HIDE_SKIN` / `hide_skin` |
| 变身流程已换效果 | `DynaBuffProcedure.class` 常量池只有 `HIDE_SKIN`，没有 `INVISI` |
| 语言文件 | 三份都含 `effect...hide_skin`，且 `json.loads` 可解析（改前 4285/4284/4285 条） |
| 重映射后的成员引用 | `PlayerModel.f_102808_/f_103374_…`、`ModelPart.f_104207_`、`LivingEntity.m_21023_`、`LivingEntityRenderer.m_7200_` 全部对上 SRG 命名（拿 SRG jar 逐个 javap 核过，不会有 NoSuchFieldError） |
| 探针新日志 | 成品 `RenderChainProbe.class` 内含「隐匿皮肤标记」（注意：`strings` 看不见中文，得用二进制 grep） |
| 隐藏器三道防泄漏 | 成品 `javap -p` 里 `onRenderPlayerPre` / `onRenderPlayerPreLast` / `takeHideCount` 都在 |
| 真·Forge 开服自测 | Forge 47.4.0 专用服务端 + GeckoLib 4.8.5，`Done (2.736s)!` 起来才算过；JarInJar 认到 2 个内嵌依赖，注册阶段无报错。服务端随后被原作者的 IP 白名单拦掉（`非法IP…本模组暂时停更`），这是已知项，单人/局域网不受影响 |

> 踩坑记录：第一次打包（11:37）其实少带了隐藏器的加固版 —— 探针改完是 11:28、b000 编于 11:29，
> 但隐藏器的 `onRenderPlayerPreLast` 是 11:32 才写进去的。删掉 `build/ccout/b000{,.ok}` 单独重编那一批、
> 再重跑 `tools/pkg.py`，成品 11:55。以后凡是「编译跑起来之后又改了代码」，必须重编那一批再打包，
> 只比对 jar 时间不够，要 `javap` 看方法在不在。

## 5. jar 为什么 335 MB（用户问的）

不是移植搞出来的胖子，原作者的 1.19.2 版就是 337.6 MB。拆开看：

| 内容 | 数量 | 解压后 | 说明 |
| --- | --- | --- | --- |
| **音频 `sounds/*.ogg`** | 480 个 | **275.6 MB（69%）** | 最大头。24 个 3 MB 以上的完整主题曲就占 143.7 MB（`ultra_miracle.ogg` 12.0 MB、`bokura_no_spectra.ogg` 10.9 MB…），都是变身/卡片播放用的 BGM |
| class | 14916 个 | 50.8 MB | MCreator 生成的 7419 个源文件（技能流程、盔甲渲染器各一套） |
| 贴图 png | 2455 个 | 34.3 MB | 已经是最优压缩，动不了 |
| geo 模型 | 210 个 | 16.6 MB | GeckoLib 骨骼模型 |
| 模型 json | 3279 个 | 14.1 MB | 含 154 个 Blockbench 导出残留（可清，才几 MB） |
| 其它（data/lang/动画/内嵌前置） | — | 约 9 MB | |

ogg 和 png 本身已是压缩格式，zip 再压一遍几乎不省 —— 所以 398 MB 解压体积压成 352 MB 就是这个道理。

真要瘦身，唯一有感的是砍 BGM：删掉 24 首 3 MB 以上的主题曲能省 ~140 MB，
代价是对应的变身音乐 / 融合卡音效变成静音。已按「先不动内容」出成品，要精简版随时说。

## 6. 还没结的账（诚实记录）

1. 本容器只能跑专用服务端，**渲染结果没法自测**。这一版必须在装了龙珠的客户端上验一次。
   回滚办法也留好了：只要日志里 `隐匿皮肤标记=true（藏皮肤 >0 帧）` 却仍然看不见模型，
   那就说明龙珠掐渲染判的不是隐身，而是别的东西（比如判效果数量/判自定义渲染器），得换思路。
2. 背包界面的人物预览走的是 `Minecraft#renderPlayer`，不经过 `RenderPlayerEvent`，
   所以那里皮肤仍然会画（隐身时代同样如此，不算回退）。
3. `RenderHijackScanner` 的扫描结论仍未用于决策（第 4/5 轮遗留）。
