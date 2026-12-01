# 压缩矿「多数时候不显示次数」：原因与修法（交付 6.6.8）

## 1. 结论先说

**自然生成**的压缩矿，方块实体里的次数一直是 0；渲染器写的是「次数 ≤ 0 就不画数字」，
所以世界里挖到的压缩矿大多没有数字。玩家自己放下的那一小部分有数字（放置时会滚次数），
挖过一次的矿也会补上数字 —— 这就是"多数时候没有"、"有时候又看得到"的来源。

## 2. 为什么会是 0（1.20.1 逐层对过字节码，不是猜）

用的是 1.20.1 官方映射 jar（`joined-1.20.1-…-srg.jar`，javap 反汇编）：

1. **世界生成阶段**走 `WorldGenRegion.setBlock`（SRG `m_6933_`）。此时区块还不是正式区块
   （`ChunkStatus.ChunkType != LEVELCHUNK`），它只往区块里塞一个**占位方块实体标签**：

   ```
   new CompoundTag(); tag.putInt("x"/"y"/"z", …); tag.putString("id", "DUMMY");
   chunkaccess.setBlockEntityNbt(tag);        // 注意：只有坐标，没有 Uses
   ```

   `ChunkAccess.setBlockState` 是 ProtoChunk 的实现，**不调用 `BlockState.onPlace`**。
   而本模组的次数正好是在 `CompressedOreBlock#onPlace` 里滚的 → 自然生成时一次都没滚。

2. **区块升级成正式区块**时（`LevelChunk(ServerLevel, ProtoChunk, PostLoadProcessor)` 构造函数
   末尾的循环），会把所有占位标签逐个提升：`getBlockEntity(pos)` → `promotePendingBlockEntity`。
   这个方法对 `id == "DUMMY"` 的分支只做一件事：

   ```
   ((EntityBlock) state.getBlock()).newBlockEntity(pos, state);   // 只建实体
   ```

   **不调用 `load(tag)`**（它的 `load` 分支只在 `id` 不是 DUMMY 时走）。所以次数既没被
   `onPlace` 写过，也没被 `load` 写过，就是字段默认值 0。

3. 只有**玩家放置**才会走 `LevelChunk.setBlockState`（SRG `m_6978_`），那里确实会调
   `BlockState.m_60696_`（= `onPlace`），于是次数被滚出来 → 那部分矿有数字。

4. 客户端能拿到几个面要画的数字，全靠 `getUpdateTag()` 里的 `Uses`；0 次时渲染器
   `if (uses > 0)` 直接跳过，玉（Jade）的提示里同样 `if (uses > 0)` 才显示 —— 两边一起"隐身"。
   玩家挖一下之后，监听器发现 0 次会补滚一次并同步给客户端，数字才出现。

用户日志也能对上：世界里有 `miners:miners_heaven` 维度（压缩矿只在那个维度自然生成），
日志里没有任何渲染/方块实体异常 —— 不是崩、不是报错，就是数据是 0。

## 3. 改了什么

`CompressedOreBlockEntity`：

- **构造函数里就滚一个 10~50 的次数** —— 覆盖"只建实体、不 load"的自然生成路径。
- **`load()` 里**：有存盘值就用（51~1000 的老方块截到 50）；没有/是 0 就重新滚一个 ——
  这样**老存档里已经生成好的压缩矿**，更新后重进世界也会显示次数，不用重新生成世界。
- **`getUpdateTag()` 里兜底**：万一内存里还是 0（当前已经加载着的旧区块），同步给客户端
  之前补一个，保证客户端拿到的次数 > 0。

`CompressedOreBlock#onPlace` 的原有逻辑保留（只在 ≤0 时滚），所以放置路径不会重复滚两次；
精准采集物品放置时 NBT 仍然是最后覆盖，次数照旧带走。

## 4. 玩家侧怎么验证

1. 装上 6.6.8 进世界（**需要重进一次世界/重新加载区块**，已经在内存里的旧区块才换新逻辑）。
2. 去矿工天堂维度随便找一块压缩矿，站在旁边看：六个面都该有白色数字（黑描边）。
3. 准星对着它，玉（Jade）的提示里也应有「剩余可挖掘次数: N」，两边数字要一致。
4. 挖一下：数字立刻 -1，方块保留；挖到 0 才消失。

## 5. 自检

| 检查 | 结果 |
|---|---|
| 全量编译（JDK 17，`tools/cc.py`，62 批 / 7433 源文件） | 62/62 rc=0，**0 error** |
| 打包（`tools/pkg.py`） | 合并 14934 class；AT 15 条未命中 0；FART rc=0；内嵌 Player Animator 177.2 KB；成品 335.9 MB |
| 成品 jar 字节码 | `m_142466_`/`m_5995_`/`m_183515_`/`m_6596_`/`m_128451_`/`m_128405_` 全部是 SRG 名，`rollUses` 等自有方法名没被动过 |
| `tools/link_audit.py`（成品 jar 全量「接收者为模组类」调用） | 107937 处引用，方法 **0** / 字段 **0** 处漏改名嫌疑 |
| 真 Forge 1.20.1 专用服务端（`testrun/boot_uses_1.log` / `boot_uses_2.log`） | 两次都以 **6.6.8** 正常 `Done (2.627s)` / `Done (2.006s)` |

两点诚实说明：

1. 容器里只有专用服务端、没有画面，**六面数字的观感仍然要你进游戏看一眼**（和上一版一样）。
2. 想用控制台 `data get block … Uses` 做一次「存盘→读回」的数值往返，但在专用服务端上
   模组自带的「非法IP白名单」会在 `Done` 之后立刻抛异常停服（6.5.x 起每版都这样，
   单人游戏不受影响），控制台命令还没来得及执行。所以这条往返验证没能跑成，
   只核到了字节码层面（`load` 的 `ifle → rollUses` 分支、`saveAdditional` 写 `Uses`）。

## 6. 一个附带的已知情况

同一个矿脉里，相邻方块会挡掉朝内的那几个面 —— 那些面的数字只有等邻居被挖走才看得到，
这是正常的（六个面都写了，不是没写）。
