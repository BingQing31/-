# 变身失败（只剩 buff、没穿上装甲）根因与两处应急开关（第 7 轮）

## 0. 先回答「变身失败」是怎么发生的

变身不是「一步到位」，而是**两段**：

```java
// procedures/LieFlasher1Procedure.java（戴拿闪光剑）
_entity.addEffect(ENERGY_PLENTIFUL, 2400);            // ← buff：当场立刻挂（同一步还穿上 HENSHIN 基础服）
player.getInventory().armor.set(3, HENSHIN_HELMET);   // ← 第一段装甲：也是当场写
... 播变身动画 ...
TokusatsuHeroCompletionPlanMod.queueServerWork(30, () -> {
   ...
   player.getInventory().armor.set(3, DYNA_HELMET);   // ← 真正的英雄装甲：延后 30 tick（1.5 秒）才写
   player.getInventory().armor.set(2, DYNA_CHESTPLATE);
   player.getInventory().armor.set(1, DYNA_LEGGINGS);
   player.getInventory().armor.set(0, DYNA_BOOTS);
});
```

**buff 是当场给的，装甲是 1.5 秒后给的** —— 只要那次延时执行没落到你身上，就会出现
「动画放完了、buff 有了、身上还是基础服/裸奔」，也就是你说的变身失败。

全工程一共 **10556 处** `queueServerWork(...)` 调用（367 个变身流程 + 所有技能/剧情），
它们全都走 `TokusatsuHeroCompletionPlanMod` 里同一个静态队列。这个队列的旧实现有两处会真的把任务弄丢：

### 病根 ①：一条任务抛异常，同一 tick 的其他任务全部静默消失，而且再也捞不回来

```java
// 旧代码
List<SimpleEntry<Runnable, Integer>> actions = ...;   // 挑出这一 tick 到期的所有任务
actions.forEach(e -> e.getKey().run());               // ← 没有 try/catch：第 3 条抛异常，第 4~N 条就不跑了
workQueue.removeAll(actions);                         // ← 更糟：这行根本没执行到
```

没被摘掉的那批任务留在队列里，计数已经是 0；下一 tick 被减成 -1，
到期判定写的是 `== 0`，于是**永远不再执行，也不会有任何日志**。
变身装甲正好就在这批里 → 偶发、无法复现、查不到原因。

### 病根 ②：延时任务捕获的是「当时那个玩家对象」，换了实例就写空

被延后的那段代码是个 lambda，它在排队的当下就把 `entity` 变量捕获进了闭包。
`Minecraft` 里这三种情况都会**换掉 `ServerPlayer` 实例**：

| 情况 | 为什么会换实例 |
| --- | --- |
| 换维度（本模组有火星维度） | `ServerPlayer#transfer` 造一个新实例，旧的丢弃 |
| 死亡重生 | `PlayerList#respawn` 用 `copyFrom` 造新实例 |
| 退出重连 | 旧实例直接移除 |

**效果（buff）会随 `copyFrom` 一起搬到新实例，装甲不会** —— 因为那次写入落在被丢弃的旧实例身上。
于是「变身这一秒刚好传送到火星 / 刚好被打死」= buff 到手、装甲没有。
龙珠那一类整合包更容易触发：boss 战里边打边变，掉线重连也常见。

## 1. 修法

### 1.1 队列加固 —— [TokusatsuHeroCompletionPlanMod.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/TokusatsuHeroCompletionPlanMod.java)

| 项目 | 旧 | 新 |
| --- | --- | --- |
| 单条任务异常 | 整批作废 + 永久沉底 + 无日志 | 独立 try/catch，失败最多重试 2 次（间隔 10 tick），按任务类节流打 `LOGGER.warn` |
| 到期判定 | `== 0`（错过一次就永久丢失） | `<= 0`，且执行前先从队列摘除 |
| 事件冒异常 | 抛到 `ServerTickEvent` 外面 | 不再外抛（不会把整个 tick 带崩） |
| 可观测性 | 无 | 每 1200 tick 打一次总览：积压条数 / 累计失败 / 已丢弃 / 补装次数 |

对外签名 `queueServerWork(int, Runnable)` 一字未改，10556 个调用点全部照旧。
新增两个静态方法给应急工具用：`purgeWorkFor(UUID)`、`pendingWorkCount()`。

### 1.2 失效实例补装 —— [QueuedWorkInspector.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/utils/QueuedWorkInspector.java)

**读闭包可以，改闭包不行**（实测 Java 17 对 lambda 隐藏类的 final 字段 `Field.set` 直接抛
`IllegalAccessException`，所以下面用的是「影子差量」而不是重定向）：

```
执行任务前：如果闭包里捕获的 ServerPlayer 已经不是当前在线实例 → 把旧实例四个盔甲槽拍快照
执行任务后：比较旧实例的四个槽，谁变了就是这条任务本来想穿的装备 → 补写到当前在线实例
玩家此刻彻底不在线：压进缓存，等他上线补（3 分钟内有效，每个 tick 检查一次）
```

- 只认 `ServerPlayer`：客户端那一份重复排队任务捕获的是 `LocalPlayer`，直接跳过，不会误搬；
- 只在「当前槽 == 旧实例执行前的槽」或「当前槽是空的」时才写，避免覆盖你这一秒里自己换上的装备；
- 补装成功会打 `LOGGER.warn("[变身补装] ...")`，方便你从 latest.log 里确认它到底有没有生效。

反射可行性已实测：lambda 隐藏类里捕获的 `Entity entity` 是 `arg$1` 形式的 `Entity` 类型字段，
`setAccessible(true)` + `get` 正常（用 1.20.1 的官方映射 jar 跑通）。字段按 `ClassValue` 缓存，
认类型不认字段名，换 SRG/官方映射都不用改。

## 2. 两个应急开关

### 2.1 任务强制终止器 `force_end_task` —— [ForceEndTaskItem.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/item/ForceEndTaskItem.java)

右键（对空气、对方块都行）一次性做 9 件事，全在 [EmergencyTerminator.endTask](../src/main/java/net/mcreator/tokusatsuherocompletionplan/utils/EmergencyTerminator.java)：

1. 丢弃**你这个玩家**还压在队列里的延时任务（防止几秒后它们又把你状态改回去）；
2. 变身/剧情记分板计数归零 —— 源码扫出的 21 个目标（DC NZG UDK CC DZ DLS NT CS DKS DKJ DKF UltraShield TerranoidG DKZ DKA Defense HZAR FJM AS T JC），
   其中 **`DC`、`T`、`JC` 三个原作里从不清零**，卡住就一直卡着；
3. 清掉玩家 NBT 上的状态标记 —— [THIPStateKeys.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/utils/THIPStateKeys.java) 是从 7427 个源文件扫出的 417 个键，已核对与原版 NBT 键（Pos/Motion/Health…）**无一个重名**；
4. 撤掉本模组给玩家挂的全部效果（含上轮的「隐匿皮肤」标记、能量充足/不足、各形态增益）；
5. 脱下英雄装甲，**放回背包**（原作退变身是直接销毁，这里改成不亏东西）；
6. 变身能量与技能变量归零（照原作 `EnergyInsufficientOverProcedure` 的退变身收尾）；
7. **解除全部物品冷却** —— 变身道具一失败就是 9000 tick（7.5 分钟）起步的冷却，全工程 1009 处 `addCooldown`，
   最长 18000 tick（15 分钟），而原作**没有任何一处**调用 `removeCooldown`，失败只能干等；
   `ItemCooldowns` 没有「全清」接口，做法是反射取那唯一的 `Map` 字段拿 key 集合，再逐个走公开 `removeCooldown`
   （走 API 而不是 `map.clear()`，否则客户端界面上的冷却转圈不会消）；
8. `/scale set pehkui:base 1` 还原体型（没装 Pehkui 时这条自己失败，不影响其他步骤）；
9. 通知客户端停掉本地正卡着的变身动画层（动画层不空时，后续变身动画会被 `!isActive()` 挡掉不播）。

处理后聊天栏会逐条回显做了什么，日志里也有 `[任务强制终止]` 一行。物品冷却 3 秒，防止误触连点。

### 2.2 音乐强制终止器 `force_end_music` —— [ForceEndMusicItem.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/item/ForceEndMusicItem.java)

- **直接右键**：立刻停音 + 开 30 秒客户端静音窗口 + 丢掉你排着的延时任务；
- **按住潜行键右键**：切换本次游戏的永久静音（重启自动恢复，不写存档）。

停音走 `ClientboundStopSoundPacket` 直发客户端，比命令稳。原因见下：

> 原作里那 6 处 `/stopsound @s`，有 **5 处命令源最后一个参数传的是 `null`**（没带实体），
> `@s` 解析不出目标 = **空操作**；还有 1 处连目标参数都没写，命令解析失败。
> 也就是说原作者想停音乐，但从来没停成功过。

静音窗口在 [EmergencyToolClient.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/client/EmergencyToolClient.java)：
`PlaySoundEvent` 是原版发声前唯一的总闸（已反编译 `SoundEngine#playSound` 确认
`ForgeHooksClient.playSound` 返回 null 就直接不播），窗口内掐掉「本模组命名空间的音效 + MUSIC/RECORDS 分类」，
原版方块、脚步、怪物叫声不受影响。

### 2.3 顺带修好的两件事

| 问题 | 证据 | 处理 |
| --- | --- | --- |
| **同一首 BGM 被叠几十份** | 12 处播放长音乐的代码写在「遍历 64 格内所有实体」的循环体里（`ImitUltramanDynaJNSXProcedure:72` 的循环里排 `queueServerWork(600, 播 ultraman_dyna_op)`，周围每有一只怪就多排一份） | 客户端加**长音乐去重闸门**：按 [LongBgmSounds.java](../src/main/java/net/mcreator/tokusatsuherocompletionplan/client/LongBgmSounds.java)（脚本解析 479 个 ogg 的真实时长，≥5 秒的 306 个事件）去重，同一首 3 秒内只播第一份。短音效不在表内，技能连发不受影响。不改那 12 处源码：12 个文件各不相同，动手比闸门风险大 |
| **戴拿强壮型最终强化：穿上就全程没声音** | `DynaStorongTypeFinalPowerUpBuffProcedure:132` 在 `onArmorTick` 的 else 分支里每 tick 执行 `/stopsound @s`，而这处的命令源**传了实体**（是唯一真正生效的那处）→ 只要这套装甲穿得不全（比如变身只写上了头盔），玩家就永远听不到声音 | 改成「确实清掉了残留装甲」才停一次音（把四段 `clearOrCountMatchingItems` 的返回值累加起来当闸门） |

`DynaChangeProcedure` 那两处失效的 `/stopsound @s` 顺手修好了命令源（换成按玩家名停音）：
它们的位置正好在「播新主题曲之前」，原作本意就是切换形态时掐掉旧 BGM。
Garamon 那处**没动** —— 它在 `*JNSXProcedure`（怪物每 tick 调用的剧情流程）里，
修好命令源反而会变成每 tick 静音。

## 3. 构建与验证

| 检查 | 结果 |
| --- | --- |
| 新代码分批 javac | 7427 个源文件（原 7419 + 新增 8）全部 0 error |
| 局部编译（新增/改动的 8 个类 + 两个改动流程） | 0 error |
| 反射可行性 | 实测：lambda 隐藏类 `arg$1` 型 `Entity` 字段可读（Java 17）；`Field.set` 被拒 → 方案已改为差量补装 |
| ogg 时长解析 | 479 个 / 164.4 分钟，≥5 秒的 306 个事件进入去重表 |
| 语言文件 | 三份各 +9 条，`json.loads` 回读通过（zh_cn 4284→4293，en_us/ja_jp 4285→4294） |
| 配方 | 两份 `crafting_shapeless`，全部原版材料（钟/红石块/铁锭；音符盒/红石块/金锭） |
| 贴图 | 两张 16×16，脚本按像素核对：急停按钮那枚红色占 35/106 不透明像素 |
| 探针 | 新增 `延时任务队列积压=N`、`变身补装=N 次` 两项 |
| Forge 开服自测 | 见下方结论 |

## 4. 仍未结的账

1. **渲染结果本容器测不到**：只能跑专用服务端。变身装甲到底有没有补上，要靠你在装了龙珠的客户端上验。
   验证方法：失败一次后翻 `logs/latest.log`，搜 `[变身补装]` —— 有这行说明这次是「换了玩家实例」那条路，
   已经被自动修好；没有这行而日志里有 `[延时任务] 第 N 次执行失败`，说明是任务本身抛异常（日志带异常栈，发我就能定位）。
2. **补装只认「装甲四件套」**：延时任务里还干了播音效、上效果、发命令这些事，那些落到失效实例上的仍然会丢
   （buff 类的事原作在流程开头就当场挂过一次，影响小）。
3. **长音乐去重窗口是 3 秒**：如果哪天出现「隔 1 秒故意重播一次同一首」的玩法，会被当成重复掐掉。
   目前全工程没有这种写法。
4. 上一轮遗留：背包界面人物预览不走 `RenderPlayerEvent`，那里皮肤仍会画（不是回退）。
