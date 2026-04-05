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
| 当前工作区   | 这一组里最低：public API 不再在扫描结束后把 indexed tree 再复制成第二棵 public tree                                    | 这是这条版本线里第一次把 public structural 路径上的 strip 阶段本身拿掉                                  |

注意：目前“同机、同口径、日常文档”的 `heapUsed` 数字只记录了 `1.1.3` 和当前工作区两组。
上面 `1.1.1` / `1.1.2` / `1.1.4` 的行是基于版本实现结构做的比较，应理解为架构级内存差异，
不是单独记录下来的 benchmark 数值。

### 位置追踪开销

实测输入约 ~200 KB。
每项跑 20 轮（含 warmup），去掉最快/最慢 20% 后取均值。

| API               | 不开追踪     | 开追踪      | 额外开销 |
|-------------------|----------|----------|------|
| `parseRichText`   | ~25.0 ms | ~31.9 ms | ~28% |
| `parseStructural` | ~24.6 ms | ~26.8 ms | ~9%  |

当前位置追踪的绝对开销没有炸，重测后看起来主要还是 `parseRichText` 更贵，
`parseStructural` 的追踪附加成本相对小很多。

### 子字符串解析：`baseOffset` / `tracker`

这一组只测固定切片（53 字符的 block 标签），专门覆盖 [源码位置追踪](zh-CN-源码位置追踪) 里的子串场景。

| API                                    | 1.1.3    | 当前       | 变化      |
|----------------------------------------|----------|----------|---------|
| `parseRichText` slice + `baseOffset`   | ~71.5 µs | ~66.6 µs | ~7% 更快  |
| `parseRichText` slice + `tracker`      | ~46.7 µs | ~41.1 µs | ~12% 更快 |
| `parseStructural` slice + `baseOffset` | ~26.9 µs | ~27.2 µs | 约持平     |
| `parseStructural` slice + `tracker`    | ~24.6 µs | ~24.8 µs | 约持平     |

结论很直接：

- `parseRichText` 子串路径比 `1.1.3` 更快
- `parseStructural` 子串路径基本持平，没有明显回退
- `tracker` 本身没有引入异常级别的额外成本

---

## 增量解析

场景：同一份 ~200 KB 文档，只改中间一个 36 字符标签。

| 步骤                                    | 耗时           | 说明               |
|---------------------------------------|--------------|------------------|
| 全量 `parseRichText`                    | ~24 ms       | 重新解析整篇 200 KB    |
| 全量 `parseStructural` + 追踪             | ~31 ms       | 只识别边界，不走 handler |
| `nodeAtOffset` 定位                     | ~0.143 ms    | 找到命中的结构节点        |
| `parseSlice` 增量解析                     | ~0.025 ms    | 只解析被改动的小切片       |
| `buildPositionTracker` 重建             | ~1.056 ms    | 仅在换行布局变化时需要      |
| **增量总计（`nodeAtOffset + parseSlice`）** | **~0.17 ms** | 光标局部重解析          |

关键点很简单：全量解析的成本跟文档大小走，`parseSlice` 的成本跟切片大小走。

---

## 病理深嵌套压力测试

输入形状：单链式 inline 嵌套，`$$bold($$bold(...x...)$$)$$`。
下表各行都使用这个形状，但层数按行分别取 5000 / 2 万 / 20 万 / 100 万 / 1000 万 / 2000 万 / 3000 万 / 4000 万 / 5000 万。

测试环境：鲲鹏 920 aarch64 / Node v24.14.0。`depthLimit` 设为各层数 + 100（确保不触发降级）。
本节的大规模高层数成绩统一使用放宽后的堆预算；具体内存占用和运行条件见表后说明。

| API                         | 1.1.0    | 1.1.1     | 1.1.2 / 当前                                 |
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

### 本轮 10M single-chain inline 重测（`parseStructural`）

这一轮按 `1.1.4` / `1.1.5` / 当前工作区分别单独起进程，命令口径为：
`taskset -c 0,1 node --max-old-space-size=12288 --expose-gc .tmp/bench-structural-10m.mjs <target>`。

| 指标                          | 1.1.4       | 1.1.5       | 当前工作区       |
|-----------------------------|-------------|-------------|-------------|
| `parseStructural(10000000)` | `~33.7 s`   | `~17.3 s`   | `~18.7 s`   |
| parse 后 `heapUsed`          | `5.63 GB`   | `4.96 GB`   | `4.96 GB`   |
| parse 后 RSS                 | `6.70 GB`   | `5.20 GB`   | `5.21 GB`   |
| GC 后 `heapUsed`             | `103.86 MB` | `103.86 MB` | `103.86 MB` |

这组数据说明两件事：

- `1.1.5` 相比 `1.1.4` 的 10M structural 路径明显更快、也更省内存
- 当前工作区继续维持 `1.1.5` 这一档的内存等级，但在这轮单机实测里速度略慢于 `1.1.5`

各版本爆栈阈值（同一环境，二分探测，±50 层）：

| API               | 1.1.0   | 1.1.1   | 1.1.2 / 当前 |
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

这不是日常主 benchmark，而是用来看 **栈安全** 和 **最坏路径** 的 stress case。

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
