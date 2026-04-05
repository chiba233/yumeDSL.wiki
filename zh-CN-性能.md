# 性能

[Home](Home) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

这一页集中整理 parser 相关的性能说明，不再把基准分散在多个 wiki 页面里。

---

## 日常文档基准

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。

### 全量解析（~200 KB）

本轮改为分版本、分进程重测：`1.1.0` / `1.1.1` / `1.1.2` / `1.1.3` / `1.1.4` / `1.1.5` /
`1.1.6` 分别单独启动一个 Node 进程，避免把多个版本放进同一进程后污染堆和 JIT 状态。测试输入
`204,803` bytes。

| API               | 1.1.0      | 1.1.1    | 1.1.2    | 1.1.3    | 1.1.4    | 1.1.5    | 1.1.6    |
|-------------------|------------|----------|----------|----------|----------|----------|----------|
| `parseRichText`   | ~4514.2 ms | ~40.6 ms | ~47.1 ms | ~40.3 ms | ~48.1 ms | ~52.0 ms | ~39.8 ms |
| `parseStructural` | ~36.1 ms   | ~39.2 ms | ~44.8 ms | ~37.3 ms | ~39.5 ms | ~34.9 ms | ~23.3 ms |

这组数据才是博客 / CMS / 编辑器文档的主基准。

可以直接读出三件事：

- `1.1.0` 的 `parseRichText` 明显异常慢，已经不应再作为当前版本线的性能参考
- `1.1.1` 到 `1.1.5` 里，`parseRichText` 最快的是 `1.1.3`
- `parseStructural` 则一路在收敛，`1.1.6` 是这一组里最快

### `onError` 版本差异（1.1.x）

这一组不是性能，而是兼容性补充。下面的结论基于同一套 fixture，对比
`parseRichText` / `stripRichText` / `parseStructural` 三个 API 在 `onError` 回调里收到的错误码序列。

| 行为组 | 版本                      |
|-----|-------------------------|
| A   | `1.1.0`、`1.1.5`         |
| B   | `1.1.1`                 |
| C   | `1.1.2`、`1.1.3`、`1.1.4` |

这说明 `1.1.x` 内部的 `onError` 语义并不是单调演进，而是至少出现过两次漂移。
后续兼容性判断现在统一以 `1.1.2` / `1.1.3` / `1.1.4` 这一组作为 `onError` 基准。

主要差异可以直接概括成三段：

- `1.1.0` 和 `1.1.5` 同组：在 `parseRichText` / `stripRichText` 上更容易把 block 退化路径报成
  `INLINE_NOT_CLOSED`；与此同时，在 `parseStructural` 上又会少报一批未闭合 / 恢复路径错误
- `1.1.1` 是单独一组：相比 `1.1.2` 到 `1.1.4`，它少报了
  `[Block/Unknown] 文本混入未知 block` 这一类 `BLOCK_CLOSE_MALFORMED`
- `1.1.2` / `1.1.3` / `1.1.4` 同组：这三版的 `onError` 语义一致，也是后续兼容性判断采用的基线

### 版本内存画像（`parseStructural`）

下面单独把最近几版 structural parser 的内存差异拆出来说。

先放本轮同机、同口径、单版本单进程实测：

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。

| 场景                                     | 1.1.4       | 1.1.5       | 1.1.7       |
|----------------------------------------|-------------|-------------|-------------|
| 200 KB dense inline，parse 后 `heapUsed` | `52.77 MB`  | `46.32 MB`  | `41.03 MB`  |
| 2 MB dense inline，parse 后 `heapUsed`   | `216.65 MB` | `146.08 MB` | `128.73 MB` |
| 20k nested inline，parse 后 `heapUsed`   | `19.95 MB`  | `65.20 MB`  | `66.37 MB`  |

同一轮采样到的 `sampledPeakRss`：

| 场景                  | 1.1.4       | 1.1.5       | 1.1.7       |
|---------------------|-------------|-------------|-------------|
| 200 KB dense inline | `116.45 MB` | `119.53 MB` | `113.57 MB` |
| 2 MB dense inline   | `350.50 MB` | `289.46 MB` | `281.85 MB` |
| 20k nested inline   | `348.50 MB` | `288.70 MB` | `281.76 MB` |

再看按版本划分的内存形态差异：

| 版本      | public `parseStructural` 的内存形态                                                                       | 实际含义                                                                                   |
|---------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| `1.1.1` | 在 two-phase 重构后的几个版本里，public structural 路径的额外内存负担最高：先建 indexed tree，再走独立 strip 阶段生成 public tree      | 吞吐比 `1.1.0` 好很多，但 public tree 的峰值内存还没专门优化                                              |
| `1.1.2` | public tree 的分配形态与 `1.1.1` 同类，但已经全迭代、不会再因深嵌套爆调用栈                                                     | 深嵌套的“爆栈问题”解决了，但 public structural 的内存峰值仍然是独立问题                                         |
| `1.1.3` | 比 `1.1.1` / `1.1.2` 更低：`stripMeta` 不再给整棵树建 `Map<IndexedStructuralNode, StructuralNode>`              | public tree 大规模运行的内存画像明显改善，20 M / 30 M / 40 M / 50 M structural parse 才能在放宽堆预算下跑完      |
| `1.1.4` | structural 内存等级与 `1.1.3` 基本同类                                                                        | `1.1.4` 的重点是共享 base-resolution 和耗时优化，不是再做一次 structural 内存布局调整                          |
| `1.1.5` | 这一条版本线里第一次把 public API 的“第二棵树”拿掉：扫描结束后不再把 indexed tree 复制成 public tree                               | public `parseStructural` 的主内存台阶在这里下降了一次；10M 级别的 parse 时间和 RSS 也一起明显改善                  |
| `1.1.6` | 与 `1.1.5` 属于同一棵 public tree 架构，但扫描期分配策略继续收紧：文本缓冲改成区间/分段累积，不再反复拼接字符串；raw / block 子帧继续共享原始源码区间，不再提前切子串 | 大规模级别上仍保持 `1.1.5` 这一档内存等级；日常文档上 `heapUsed` / RSS 继续下降，原因不是又改了一次树结构，而是扫描期少了很多临时字符串和中间对象 |
| `1.1.7` | 架构同 `1.1.6`，优化集中在 render 层和扫描期常数：render 层 `trimBlockBoundaryTokens` 不再全量 clone children 数组；`flushBuffer` 对常见 1–2 对 segment 直接拼接避免临时数组 | 2 MB dense inline `heapUsed` 从 `1.1.6` 的 ~138 MB 降到 ~129 MB；其余场景保持同档 |

可以把 `1.1.5` → `1.1.6` → `1.1.7` 的关系直接理解成：`1.1.5` 先把 public structural 的大内存台阶拿掉，`1.1.6` 在同一架构上压扫描期常数，`1.1.7` 继续在 render 层和小路径上挤余量。

### 位置追踪开销

实测输入约 ~200 KB（`204,840` bytes），每项 20 次采样。

| API               | 不开追踪      | 开追踪       | 额外开销   |
|-------------------|-----------|-----------|--------|
| `parseRichText`   | ~22.45 ms | ~34.07 ms | ~51.8% |
| `parseStructural` | ~14.88 ms | ~18.49 ms | ~24.3% |

这一轮的实际值说明：

- `trackPositions` 的成本没有失控，但确实不是“零开销”
- `parseRichText` 的追踪附加成本明显高于 `parseStructural`
- 如果要省预算，优先盯 `parseRichText + trackPositions`

### 子字符串解析：`baseOffset` / `tracker`

这一组使用固定 53 字符切片，专门测 [源码位置追踪](zh-CN-源码位置追踪) 里的子串场景。每项 800 次采样。

| API                     | `baseOffset` | `tracker` | 说明   |
|-------------------------|--------------|-----------|------|
| `parseRichText` slice   | ~23.78 µs    | ~20.62 µs | 同一量级 |
| `parseStructural` slice | ~14.26 µs    | ~13.47 µs | 同一量级 |

这组实测值说明：

- `baseOffset` / `tracker` 都维持在几十微秒量级
- `tracker` 没有把子串解析放大成毫秒级路径
- `parseStructural` 的子串解析仍然比 `parseRichText` 更轻

---

## 增量解析

场景：同一份 ~200 KB 文档，只改中间一个 36 字符标签。`nodeAtOffset` / `parseSlice` 走旧树 + 命中切片，`buildPositionTracker`
单独重建。采样次数：

- 全量 parse：20 次
- `nodeAtOffset` / `parseSlice`：1600 次
- `buildPositionTracker`：400 次

| 步骤                                    | 耗时             | 说明                 |
|---------------------------------------|----------------|--------------------|
| 全量 `parseRichText`                    | ~19.45 ms      | 重新解析整篇 200 KB      |
| 全量 `parseStructural` + 追踪             | ~18.85 ms      | 重建结构树和位置           |
| `nodeAtOffset` 定位                     | ~456.76 µs     | 在旧结构树上定位命中节点       |
| `parseSlice` 增量解析                     | ~8.36 µs       | 只解析命中的 36 字符切片     |
| `buildPositionTracker` 重建             | ~997.18 µs     | 仅在换行布局变化时需要        |
| **增量总计（`nodeAtOffset + parseSlice`）** | **~465.12 µs** | 不重建 tracker 的局部重解析 |

这组数据把增量解析的边界说得很清楚：

- 全量 parse 是十几到二十毫秒级
- `nodeAtOffset + parseSlice` 仍然在亚毫秒级
- 真正显著的附加项是 `buildPositionTracker`，而它只在换行布局变化时需要

---

## 病理深嵌套压力测试

输入形状：单链式 inline 嵌套，`$$bold($$bold(...x...)$$)$$`。
下表各行都使用这个形状，但层数按行分别取 5000 / 2 万 / 20 万 / 100 万 / 1000 万 / 2000 万 / 3000 万 / 4000 万 / 5000 万。

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。`depthLimit` 设为各层数 + 100（确保不触发降级）。
本节的大规模高层数成绩统一使用放宽后的堆预算；具体内存占用和运行条件见表后说明。

| API                         | 1.1.0    | 1.1.1     | 1.1.2-1.1.4                                | 1.1.5             | 1.1.6             |
|-----------------------------|----------|-----------|--------------------------------------------|-------------------|-------------------|
| `parseStructural(5000)`     | 栈溢出      | ~7119 ms  | **~19 ms**                                 | **~33.73 ms**      | **~36.30 ms**      |
| `parseRichText(5000)`       | ~9731 ms | ~17216 ms | **~23 ms**                                 | **~41.12 ms**      | **~34.58 ms**      |
| `parseStructural(20000)`    | —        | —         | **~61 ms**                                 | **~44.79 ms**      | **~37.89 ms**      |
| `parseRichText(20000)`      | —        | —         | **~61 ms**                                 | **~134.35 ms**     | **~53.58 ms**      |
| `parseStructural(200000)`   | —        | —         | **~667 ms**                                | **~361.20 ms**     | **~421.45 ms**     |
| `parseRichText(200000)`     | —        | —         | **~844 ms**                                | **~1096.81 ms**    | **~1209.64 ms**    |
| `parseStructural(1000000)`  | —        | —         | **~2.8 s**                                 | **~2.39 s**        | **~2.50 s**        |
| `parseRichText(1000000)`    | —        | —         | **~6.4 s**                                 | **~6.20 s**        | **~6.00 s**        |
| `parseStructural(10000000)` | —        | —         | **~28.6 s**                                | **~17.3 s**（单独重测） | **~18.7 s**（单独重测） |
| `parseRichText(10000000)`   | —        | —         | **~50 s**                                  | 同类，未单独重测          | 同类，未单独重测          |
| `parseStructural(20000000)` | —        | —         | **~89.9 s**（`--max-old-space-size=12288`）  | 同类，未单独重测          | 同类，未单独重测          |
| `parseStructural(30000000)` | —        | —         | **~163.1 s**（`--max-old-space-size=18432`） | 同类，未单独重测          | 同类，未单独重测          |
| `parseStructural(40000000)` | —        | —         | **~210.0 s**（`--max-old-space-size=24576`） | 同类，未单独重测          | 同类，未单独重测          |
| `parseStructural(50000000)` | —        | —         | **~224.1 s**（`--max-old-space-size=32768`） | 同类，未单独重测          | 同类，未单独重测          |

注：`1.1.5` / `1.1.6` 目前单独重测到了 `1000000`，`parseStructural(10000000)` 也有单独实测；
`20000000+` 以上高层数行仍按 `1.1.2+` 的全迭代同类路径理解，没有为本页单独重复跑分。

注：现在 public `parseStructural(2000 万)` 已可完成，因为 `stripMeta` 改成了直接构造 public tree，
不再经过 `Map<IndexedStructuralNode, StructuralNode>` 中间映射。上面的 2000 万 / 3000 万 /
4000 万 / 5000 万层成绩分别使用 `NODE_OPTIONS=--max-old-space-size=12288 / 18432 / 24576 / 32768`，结束时大约占用：

- 1000 万这一档可按约 `--max-old-space-size=8192` 理解，作为工程经验值基本合理。
  这个数不是单独记录下来的 benchmark 配置，所以应视为估算口径，不是日志化实测值。
- 2000 万：10.7 GB heap / 11.9 GB RSS
- 3000 万：16.1 GB heap / 17.0 GB RSS
- 4000 万：21.4 GB heap / 22.7 GB RSS
- 5000 万：26.8 GB heap / 28.0 GB RSS

如果仍使用 Node 默认堆上限，高层 public tree 路径仍可能因内存预算不足而 OOM。

各版本爆栈阈值（同一环境，二分探测，±50 层）：

| API               | 1.1.0   | 1.1.1   | 1.1.2+   |
|-------------------|---------|---------|----------|
| `parseStructural` | ~3172 层 | ~1611 层 | 无上限（全迭代） |
| `parseRichText`   | ~3269 层 | ~3221 层 | 无上限（全迭代） |

1.1.2 消除了三个独立的深嵌套瓶颈：

1. **栈溢出**——`parseNodes`、`renderNodes`、`stripMeta`、`extractText`、`materializeTextTokens`
   五条递归路径全部改为显式栈迭代，嵌套深度仅受堆内存限制
2. **`materializeTextTokens` O(n²) 重复遍历**（render 层）——每层 handler 调用都递归遍历
   整棵子树。用 `materializedArrays` WeakSet 标记已处理子树，后续调用跳过 → O(n)
3. **`findInlineClose` / `findTagArgClose` O(n²) 前扫**（structural 层）——每层 inline
   标签都要前扫到匹配的关闭符。改为 lazy close：inline 子帧在父帧 text 上继续逐字符
   扫描，遇到 `)$$` 自动完成；gating 确定 inline-only 时跳过 `getTagCloserType` → O(n)

5000 层 `parseRichText`：1.1.1 ~17 s → 1.1.2 **~23 ms**（提升 ~740 倍）。

到 `1.1.2` 以后，这一条版本线在“是否会爆栈”这个问题上已经完成代际切换：

- `1.1.0` / `1.1.1` 需要担心调用栈上限
- `1.1.2+` 主要变成“堆预算够不够”的问题

因此这部分应该当成 **栈安全** 和 **最坏路径复杂度** 的长期说明，而不是每个补丁版都要重新刷一遍的日常主基准。

---

## 轻量工具操作

测试输入约 ~200 KB（200,067 字符，6,121 个结构节点，5,509 个渲染 token）。

| 操作                | 耗时       | 说明                         |
|-------------------|----------|----------------------------|
| `printStructural` | ~3.3 ms  | 无损 round-trip              |
| `buildZones`      | ~0.62 ms | 产出 1,837 个 zone            |
| `walkTokens`      | ~0.38 ms | 访问 10,711 次                |
| `mapTokens` 恒等    | ~1.0 ms  | 主要是包装成本                    |
| `mapTokens` 变换    | ~1.2 ms  | 将整棵树中的 `bold` 改名为 `strong` |

在编辑器管线里，这些工具操作相对 parser 本体几乎可以视为免费。
