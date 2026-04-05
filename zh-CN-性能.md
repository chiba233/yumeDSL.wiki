# 性能

[Home](Home) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

这一页集中整理 parser 相关的性能说明，不再把基准分散在多个 wiki 页面里。

---

## 日常文档基准

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。

### 全量解析（~200 KB）

本轮改为分版本、分进程重测：`1.1.0` / `1.1.1` / `1.1.2` / `1.1.3` / `1.1.4` / `1.1.5` /
当前工作区分别单独启动一个 Node 进程，避免把多个版本放进同一进程后污染堆和 JIT 状态。测试输入
`204,803` bytes，命令口径为
`taskset -c 0,1 node .tmp/bench-richtext.mjs <target>`。

| API               | 1.1.0      | 1.1.1    | 1.1.2    | 1.1.3    | 1.1.4    | 1.1.5    | 当前       |
|-------------------|------------|----------|----------|----------|----------|----------|----------|
| `parseRichText`   | ~4514.2 ms | ~40.6 ms | ~47.1 ms | ~40.3 ms | ~48.1 ms | ~52.0 ms | ~39.8 ms |
| `parseStructural` | ~36.1 ms   | ~39.2 ms | ~44.8 ms | ~37.3 ms | ~39.5 ms | ~34.9 ms | ~23.3 ms |

这组数据才是博客 / CMS / 编辑器文档的主基准。

可以直接读出三件事：

- `1.1.0` 的 `parseRichText` 明显异常慢，已经不应再作为当前版本线的性能参考
- `1.1.1` 到 `1.1.5` 里，`parseRichText` 最快的是 `1.1.3`
- `parseStructural` 则一路在收敛，当前工作区是这一组里最快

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

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。命令口径为
`taskset -c 0,1 node --expose-gc .tmp/compare-structural-memory.mjs <target>`。

| 场景                                     | 1.1.4       | 1.1.5       | 当前工作区       |
|----------------------------------------|-------------|-------------|-------------|
| 200 KB dense inline，parse 后 `heapUsed` | `59.66 MB`  | `51.58 MB`  | `48.88 MB`  |
| 2 MB dense inline，parse 后 `heapUsed`   | `232.52 MB` | `180.02 MB` | `147.26 MB` |
| 20k nested inline，parse 后 `heapUsed`   | `21.80 MB`  | `72.20 MB`  | `14.65 MB`  |

同一轮采样到的 `sampledPeakRss`：

| 场景                  | 1.1.4       | 1.1.5       | 当前工作区       |
|---------------------|-------------|-------------|-------------|
| 200 KB dense inline | `127.53 MB` | `119.22 MB` | `117.30 MB` |
| 2 MB dense inline   | `359.15 MB` | `312.37 MB` | `295.54 MB` |
| 20k nested inline   | `351.22 MB` | `310.52 MB` | `294.28 MB` |

再看按版本划分的内存形态差异：

| 版本      | public `parseStructural` 的内存形态                                                                  | 实际含义                                                                              |
|---------|-------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| `1.1.1` | 在 two-phase 重构后的几个版本里，public structural 路径的额外内存负担最高：先建 indexed tree，再走独立 strip 阶段生成 public tree | 吞吐比 `1.1.0` 好很多，但 public tree 的峰值内存还没专门优化                                         |
| `1.1.2` | public tree 的分配形态与 `1.1.1` 同类，但已经全迭代、不会再因深嵌套爆调用栈                                                | 深嵌套的“爆栈问题”解决了，但 public structural 的内存峰值仍然是独立问题                                    |
| `1.1.3` | 比 `1.1.1` / `1.1.2` 更低：`stripMeta` 不再给整棵树建 `Map<IndexedStructuralNode, StructuralNode>`         | public tree 大规模运行的内存画像明显改善，20 M / 30 M / 40 M / 50 M structural parse 才能在放宽堆预算下跑完 |
| `1.1.4` | structural 内存等级与 `1.1.3` 基本同类                                                                   | `1.1.4` 的重点是共享 base-resolution 和耗时优化，不是再做一次 structural 内存布局调整                     |
| `1.1.5` | 这一条版本线里第一次把 public API 的“第二棵树”拿掉：扫描结束后不再把 indexed tree 复制成 public tree                          | public `parseStructural` 的主内存台阶在这里下降了一次；10M 级别的 parse 时间和 RSS 也一起明显改善             |
| `1.1.6` | 与 `1.1.5` 属于同一棵 public tree 架构，但继续减少扫描期临时分配：文本缓冲不再反复字符串拼接，raw / block 子帧也不再提前切子串                | 大规模级别上仍保持 `1.1.5` 这一档内存等级；日常文档上 `heapUsed` / RSS 继续下降，说明优化主要打在扫描期常数和中间对象上         |

具体看 `1.1.5` 和 `1.1.6` 的区别，可以直接总结成一句话：

- `1.1.5` 解决的是“public structural 结果树重复构造”这个大台阶问题
- `1.1.6` 解决的是“扫描过程中临时字符串和中间分配过多”这个常数问题

所以这两版不是同一类优化：

- `1.1.5` 更像是内存布局层级的结构调整
- `1.1.6` 更像是在保留 `1.1.5` 架构前提下，继续压扫描期的瞬时分配和常数

### 位置追踪开销

位置追踪的额外成本长期都比较可控，重点不在“绝对值是多少”，而在“开销主要落在哪条路径”：

- `parseRichText` 开启追踪后的附加成本通常更明显，因为 render 路径最终要把位置信息附着到渲染 token 上
- `parseStructural` 开启追踪后的相对开销通常更小，因为它本来就在保留结构边界和源码区间

实践上可以把它理解成：

- 编辑器 / 标注工具如果需要源码映射，默认开 `trackPositions` 是合理的
- 真正需要精打细算的场景，优先关注 `parseRichText` 的追踪成本，而不是 `parseStructural`

### 子字符串解析：`baseOffset` / `tracker`

子字符串解析的关注点也不应该放在某一轮具体数字，而是看语义和量级有没有回退。到 `1.1.x`
当前这条版本线为止，可以稳定地总结成三点：

- `baseOffset` 路径保持轻量，适合“我知道切片来自全文哪个偏移”的场景
- `tracker` 路径也维持在同一量级，没有出现为了位置修正而把子串解析放大一个数量级的情况
- `parseStructural` 和 `parseRichText` 的子串路径都没有出现需要单独规避的异常回退

也就是说，`baseOffset` / `tracker` 可以继续视为可放心用于编辑器增量场景的基础设施能力。

---

## 增量解析

这里最重要的是结论，不是某一轮跑出来的小数点：

- 全量 `parseRichText` / `parseStructural` 的成本跟文档大小走
- `nodeAtOffset` + `parseSlice` 的成本跟命中切片大小走
- `buildPositionTracker` 只有在换行布局变化时才需要重建；如果只是行内编辑，旧 tracker 往往还能复用

所以增量解析真正的价值不是“比全量快一点”，而是把“重扫整篇文档”变成“只处理命中的那一小块”。

---

## 病理深嵌套压力测试

输入形状：单链式 inline 嵌套，`$$bold($$bold(...x...)$$)$$`。
下表各行都使用这个形状，但层数按行分别取 5000 / 2 万 / 20 万 / 100 万 / 1000 万 / 2000 万 / 3000 万 / 4000 万 / 5000 万。

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。`depthLimit` 设为各层数 + 100（确保不触发降级）。
本节的大规模高层数成绩统一使用放宽后的堆预算；具体内存占用和运行条件见表后说明。

| API                         | 1.1.0    | 1.1.1     | 1.1.2+                                      |
|-----------------------------|----------|-----------|--------------------------------------------|
| `parseStructural(5000)`     | 栈溢出      | ~7119 ms  | **~19 ms**                                 |
| `parseRichText(5000)`       | ~9731 ms | ~17216 ms | **~23 ms**                                 |
| `parseStructural(20000)`    | —        | —         | **~61 ms**                                 |
| `parseRichText(20000)`      | —        | —         | **~61 ms**                                 |
| `parseStructural(200000)`   | —        | —         | **~667 ms**                                |
| `parseRichText(200000)`     | —        | —         | **~844 ms**                                |
| `parseStructural(1000000)`  | —        | —         | **~2.8 s**                                 |
| `parseRichText(1000000)`    | —        | —         | **~6.4 s**                                 |
| `parseStructural(10000000)` | —        | —         | **~28.6 s**                                |
| `parseRichText(10000000)`   | —        | —         | **~50 s**                                  |
| `parseStructural(20000000)` | —        | —         | **~89.9 s**（`--max-old-space-size=12288`）  |
| `parseStructural(30000000)` | —        | —         | **~163.1 s**（`--max-old-space-size=18432`） |
| `parseStructural(40000000)` | —        | —         | **~210.0 s**（`--max-old-space-size=24576`） |
| `parseStructural(50000000)` | —        | —         | **~224.1 s**（`--max-old-space-size=32768`） |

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

| API               | 1.1.0   | 1.1.1   | 1.1.2+      |
|-------------------|---------|---------|------------|
| `parseStructural` | ~3172 层 | ~1611 层 | 无上限（全迭代）   |
| `parseRichText`   | ~3269 层 | ~3221 层 | 无上限（全迭代）   |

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
