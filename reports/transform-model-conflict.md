# 变身模型消失：与其它模组的冲突定位（第 4 轮）

## 用户判断
「单模组 + 前置」环境不复现，怀疑是整合包里其它模组的化学反应。

## 结论（有代码级证据）
**是模组冲突，首要嫌疑：`dragonminez`（龙珠模组 Dragon Mine Z）2.2.1。**
它用 mixin 把**整个玩家渲染**接管了：只要它在 mods 里，任何模组装在玩家身上的
「自定义盔甲模型」（我们的变身外形就是这一类）都画不出来 —— 表现就是透明人。

## 证据链

### 1. 现场证据：上一版 jar 的自检日志（用户 60 模组环境的 debug.log）
```
[THIP-DIAG] ★刚换上 穿着: HEAD=ultraman_final_power_up_helmet ... || 隐身效果=true || isInvisible=false
[THIP-DIAG] ② GeckoLib 盔甲渲染器被调用 0 次 → 渲染器压根没接上
[THIP-DIAG] ★刚换上 穿着: HEAD=henshin_helmet ...        || 隐身效果=false || isInvisible=false
[THIP-DIAG] ② GeckoLib 盔甲渲染器被调用 0 次
```
整份日志共 47 次自检汇报，盔甲渲染次数**全部为 0**。（henshin 那条是换装当 tick 就打印、
还没来得及渲染，不能算独立证据；但另外 46 次都覆盖了完整的 2 秒渲染窗口，始终 0 次
→ 与隐身无关，是玩家渲染这一整条没走到 GeckoLib 的盔甲层。）

### 2. 我们的渲染链路只有一条路（代码事实）
`item/*Item.java#initializeClient` → Forge `IClientItemExtensions#getHumanoidArmorModel`
→ 由原版 `HumanoidArmorLayer#renderArmorPiece` 调用（已反编译 1.20.1 mapped jar 核对：
`renderArmorPiece` 里唯一的入口是 `getArmorModelHook(...)` → `IClientItemExtensions.of(stack).getHumanoidArmorModel(...)`）。
`HumanoidArmorLayer.render` 本身**没有**任何隐身/旁观者判断，
`LivingEntityRenderer#render` 只在 `entity.isSpectator()` 时跳过渲染层
（已核对 `m_5833_` = isSpectator、`m_20145_` = isInvisible，隐身不会让盔甲层失效）。

结论：这条路的总闸是 `PlayerRenderer#render`。**谁在它之前 return/cancel，谁就让我们的模型归零。**

### 3. 谁动了这个总闸（从用户 debug.log 的 mixin 记录 + 实际 jar 反查）
日志里注入玩家渲染链的模组只有四个：

| 模组 | 注入点 | 是否会掐掉渲染 |
| --- | --- | --- |
| playeranimator | `PlayerRenderer`(RETURN)、`HumanoidArmorLayer`(构造器 RETURN)、`EntityRenderDispatcher`(只取消 renderShadow) | 否（已反编译核对，无 HEAD+cancellable） |
| oculus | `HumanoidArmorLayer` / `EntityRenderDispatcher`：包一层 buffer（`entity_render_context`） | 否（只包装 buffer） |
| artifacts / expandability | `LivingEntityRenderer` 仅 accessor；`swimming.client.PlayerRendererMixin` | 待复核（accessor 无害） |
| **dragonminez** | **`client.PlayerRendererMixin` → `PlayerRenderer#render`，`@At("HEAD")` + `cancellable`** | **是** |

dragonminez 注入后的等价代码（反编译 `com/dragonminez/mixin/client/PlayerRendererMixin.class`，
jar 来自 Modrinth 官方分发 `dragonminez-2.2.1.jar`，按 HTTP Range 抽取单个 class）：

```java
@Mixin(PlayerRenderer.class)
class PlayerRendererMixin {
    @Inject(method = "render(LAbstractClientPlayer;FFLPoseStack;LMultiBufferSource;I)V",
            at = @At("HEAD"), cancellable = true)
    private void dmz$onRender(AbstractClientPlayer player, float yaw, float partial,
                              PoseStack ps, MultiBufferSource buf, int light, CallbackInfo ci) {
        DMZPlayerRenderer r = DMZRendererCache.getRenderer(player);
        if (r == null) return;
        r.render(player, yaw, partial, ps, buf, light);   // 用它自己的 GeckoLib 模型画这个玩家
        ci.cancel();                                      // ← 原版 PlayerRenderer#render 整条作废
    }
}
```

而 `DMZRendererCache.getRenderer(player)` 的条件（同 jar 反编译）：

```java
if (context == null || !(player instanceof AbstractClientPlayer)) return null;
return StatsProvider.get(StatsCapability.INSTANCE, player)
       .map(s -> { ... return cachedRenderer 或 createRenderer(race, gender, form, pov); })
       .orElse(null);
```
`createRenderer(...)` **任何入参都返回一个 `DMZPlayerRenderer`**：
race 为空时按 `"human"` 走，`getRaceCharacter` 取不到配置就用空串模型，
连抛异常时的 catch 分支也是 `new DMZPlayerModel("human","")` + `new DMZPlayerRenderer(...)`。
→ 也就是说：**装了 dragonminez 之后，客户端玩家的渲染基本必然被它接管并 cancel。**

`ci.cancel()` 发生在方法体之前，所以：
- Forge 的 `RenderPlayerEvent.Pre` **连发布都不会发布**（原版 `PlayerRenderer#render` 第 2 行才 post 事件）；
- `LivingEntityRenderer#render` 不执行 → `this.layers` 循环不执行 → `HumanoidArmorLayer` 不执行
  → GeckoLib `getHumanoidArmorModel` 不执行 → **变身模型 0 次绘制 = 透明人**。

### 4. 时间线也对得上
`16:31:11.763` 刚换上时 `isInvisible=false`（用户说的「刚变有一帧正常模型」），
两秒后 `isInvisible=true`；整段窗口盔甲渲染始终 0 次。隐身只是让原版身体也不画，
所以画面从「一帧正常」彻底变成「什么都没有」。

### 5. 顺带排除的嫌疑
- **Embeddium/Rubidium**：日志里 `Force-disabling mixin 'features.render.entity.shadows.EntityRenderDispatcherMixin' as rule 'mixin.features.render.entity' (added by mods [oculus]) disables it` —— 它的实体渲染相关 mixin 已被 oculus 关掉，且不管盔甲层。
- **mixin 兼容性警告**（`kuma_api` JAVA_17、`oculus` JAVA_8 等）只是版本提示，无注入失败记录。
- **jar-in-jar 的 Player Animator**：日志 `Attempted to select a dependency jar for JarJar which was passed in as source: playeranimator` → 用户另装了同版本独立 jar，Forge 取独立那份，模组列表里只有一份 `playeranimator 1.0.2-rc1+1.20`，无重复加载。
- 渲染期无被吞掉的异常（`latest-2.log` 内无本模组堆栈、无 GeckoLib 报错）。

## 这一轮做了什么
1. **`client/RenderHijackScanner.java`（新增，只读）**：启动后扫描每个已装模组 jar 里的
   `*.mixins.json`，逐个读出 mixin 类字节码，凡是注入
   `PlayerRenderer` / `LivingEntityRenderer` / `HumanoidArmorLayer` / `EntityRenderDispatcher`
   且带 `HEAD + cancellable + cancel` 的，列为 ★★ 嫌疑并写进日志（附模组 id、版本、jar 名、类名）。
   不改任何渲染行为，不读玩家数据。
2. **`client/RenderChainProbe.java`（升级判定树）**：新增按帧计数，一次测试就能分清三种断点：
   - **结论 A**：`RenderPlayerEvent.Pre` 到达 0 次 → 渲染在事件之前就被 mixin 掐掉（dragonminez 这种）→ 直接打印嫌疑名单；
   - **结论 B**：事件到达但 `isCanceled()` → 有模组在事件层取消玩家渲染；
   - **结论 C**：事件正常但盔甲层仍 0 次 → 逐件打印每件盔甲的 `IClientItemExtensions` 实现类，
     看 GeckoLib 钩子是不是被别的模组顶掉了。
   另外记录这 2 秒内第三人称帧数，避免「其实你在第一人称」导致误判。
3. 重新编译 7417 个源文件 + 打包（含内嵌 Player Animator）。

## 用户可以马上做的两个验证（各 1 分钟）
1. **只把 `dragonminez-2.2.1.jar` 移出 mods**（其余 59 个模组都留着），进游戏变身看模型。
   能正常显示 → 冲突确认。
2. 或者不变身，**穿上普通铁甲按 F5 看第三人称**：如果连铁甲都不显示，
   同样说明玩家渲染被 dragonminez 整条接管了（这是它的 bug，不是我们的）。

## 复现命令
```bash
# 只读抽取远程 jar 里的单个 class（不需要整包下载）
python3 tools/rangezip.py <jar-url> <size> list "mixins.json$"
python3 tools/rangezip.py <jar-url> <size> cat "com/dragonminez/mixin/client/PlayerRendererMixin.class" > /tmp/x.class
/opt/jdks/java-17/bin/javap -p -c /tmp/x.class
# 本地构建
bash tools/build_and_pkg.sh
```

## 下一步的两种修法（等验证结果选一个）
- **A. 只加防御（推荐先做）**：模组加载时若发现 ★★ 嫌疑，直接在日志/聊天栏提示
  「本模组的变身模型与 X 模组冲突」，用户自行取舍；我们不动别人的渲染。
- **B. 自带兜底画法**：检测到「玩家渲染被上游掐掉」时，改用
  `RenderLevelStageEvent(AFTER_ENTITIES)` 自己把变身模型画在世界坐标里。
  代价：要复刻原版玩家姿态数学（下蹲/游泳/睡觉/缩放），整合包里其它模组的盔甲层特效也不再叠加。
