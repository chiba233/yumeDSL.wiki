# 线性时间复杂度

[Home](Home) | [性能](zh-CN-性能) | [源码位置追踪](zh-CN-源码位置追踪)

这一页说明 `parseStructural` 和 `parseRichText` 为什么都是 **Θ(n)**，_n_ 到底指什么，以及
实际运行时的常数倍率由什么决定。

---

## 核心结论

从 `1.1.2` 起，两条解析入口的最坏路径均为 **Θ(n)**：

| API               | 最坏路径 | 原因                                                      |
|-------------------|------|---------------------------------------------------------|
| `parseStructural` | Θ(n) | 单个扫描指针 `i` 的 `while` 主循环；没有逐层前扫                         |
| `parseRichText`   | Θ(n) | `parseStructural` Θ(n) + render/materialize Θ(n) = Θ(n) |

### 1.1.2 做了什么

消除了两个独立的 O(n²) 瓶颈：

1. **Structural 层 — 去掉了 inline 前扫。**
   `1.1.2` 之前，每一层 inline 嵌套都调用 `findInlineClose` / `findTagArgClose`（scanner.ts）
   前扫匹配关闭符。_d_ 层嵌套各扫 ~n 字符，最坏 O(n·d) = O(n²)。

   现在：inline 子帧在主循环里追踪 `parenDepth` 计数器，遇到 `)$$` / `)%` / `)*` 时就地判定
   form（structural.ts push 处注释：_"不需要预扫 findTagArgClose … 纯 inline 深嵌套保持 O(n)"_）。
   旧的 `findInlineClose` / `findTagArgClose` 仍存在于 scanner.ts，但**只**在
   `getTagCloserType`（root/block 级 form 判定）和 `findBlockClose`（block 关闭边界搜索）中被
   调用；inline 帧内部不会进入这两条路径。

2. **Render 层 — 消除 `materializeTextTokens` 重复遍历。**
   之前每次 handler 调用都递归遍历整棵子树。现在用模块级 `WeakSet`（builders.ts 中的
   `materializedArrays`）标记已处理数组，后续调用命中同一数组直接跳过（builders.ts 第 83–86 行），
   O(n²) → O(n)。

两处修复的详细说明见[性能](zh-CN-性能)页的深嵌套章节。

### 仍存在的前扫路径

`getTagCloserType` 仍在 root/block 级调用 `findTagArgClose`（structural.ts 第 756 行）
来判断标签是 inline / raw / block 形态。这**不会**重新引入 O(n²)，原因：

- 它只在顶层帧或 block 内容帧中执行——不在每层嵌套中执行。
- `findBlockClose`（scanner.ts）内部自行管理嵌套 block 深度，跳过内层 raw 段（`findRawClose`）
  和内层 inline 段（`findInlineClose`），每个源码字符最多被一次 skip 调用覆盖，单次
  `findBlockClose` 的总工作量仍为 O(n)。

---

## _n_ 的定义

```
n = text.length          // UTF-16 code units
```

本库的基准 fixture 基本是 ASCII DSL 语法，bytes ≈ code units ≈ characters。各基准的输入规模：

| 基准组    | n       |
|--------|---------|
| 全量解析   | 204,803 |
| 位置追踪   | 204,840 |
| 轻量工具操作 | 200,067 |

深嵌套基准里的测试参数是嵌套层数 _d_，但每层只增加常数个源码字符，所以
_n = c · d + O(1)_，**Θ(n) = Θ(d)**。

---

## 经验常数（v1.1.7）

数据均来自[性能](zh-CN-性能)页，同一环境（鲲鹏 920 / Node v24.14.0）。

### 全量解析（~200 KB，n = 204,803）

| API               | 耗时       | 每 code unit |
|-------------------|----------|-------------|
| `parseRichText`   | ~30.6 ms | ~149 ns     |
| `parseStructural` | ~23.3 ms | ~114 ns     |

### 开启位置追踪（~200 KB，n = 204,840）

| API               | 耗时        | 每 code unit |
|-------------------|-----------|-------------|
| `parseRichText`   | ~34.07 ms | ~166 ns     |
| `parseStructural` | ~18.49 ms | ~90 ns      |

### 轻量工具操作（~200 KB，n = 200,067）

| 操作                | 耗时       | 量级说明                                            |
|-------------------|----------|-------------------------------------------------|
| `printStructural` | ~3.3 ms  | ~16.5 ns/char — Θ(节点文本总长)                        |
| `buildZones`      | ~0.62 ms | Θ(顶层节点数)；此基准中 6,121 个节点产出 1,837 个 zone           |
| `walkTokens`      | ~0.38 ms | Θ(token 总数)；10,711 次访问                           |

`buildZones` 只遍历顶层 `StructuralNode[]` 数组（zones.ts），成本跟顶层节点数成正比，不直接
跟源码长度挂钩。上面折算出的 ~3.1 ns/char 是这组基准下的派生值，不应外推到节点/字符比差异较大的
输入上。

这些常数和具体机器、具体基准绑定，不同组之间不能横向比较。

### 工具函数的栈安全说明

两条解析入口（`parseStructural`、`parseRichText`）和 `materializeTextTokens` 已全部改为
显式栈迭代（`while` + 手动栈）。但以下工具函数仍使用**原生递归**：

| 函数                 | 递归方式                                    | 栈安全？       |
|--------------------|-------------------------------------------|------------|
| `printStructural`  | `printNodes` 递归调用自身处理 children              | 否——深树可能溢出  |
| `walkTokens`       | `walk` 递归调用自身处理嵌套 token value               | 否          |
| `mapTokens`        | `map` 递归调用自身处理嵌套 token value                | 否          |

对典型文档深度（几百层以内）没有影响。只有在达到数万层的病理输入时才需要关注——也就是 `1.1.2`
里把 parser 本体改成迭代式的那类场景。

---

## 常数倍率由什么决定

复杂度始终是 Θ(n)，但同样的 _n_ 实际花多少时间，取决于
**每个源码字符背后引发多少工作**。四个维度起主导作用：

### 1. 标签密度

扫描器命中标签前缀、进入 open/close/gating 逻辑的频率。

| 输入画像           | 有效倍率    |
|----------------|---------|
| 纯文本 / 低 DSL 密度 | ~1×     |
| 常规富文本          | ~1.5–3× |
| dense inline   | ~3–6×   |
| dense + 深嵌套    | ~4–8×   |

### 2. 输出节点密度

每字符产出的节点越多 → 对象分配越多、`children` 数组操作越多、`parseRichText` 路径上 token
物化越多。

structural 扫描器的 `flushBuffer` 对常见的 1–2 段文本使用 segment-pair 直拼优化
（structural.ts 第 294–297 行），避免分配临时数组，使得典型输入下单次 flush 的常数很小。

### 3. 树形状：宽 vs. 深

dense siblings 和 deep chain 在 _n_ 相近时有不同的 cache 行为和 `children` 挂接模式。
[性能](zh-CN-性能)页的内存画像已经证明：200 KB dense inline 和 20k nested inline 在相近输入规模
下的 heap/RSS 差异明显。

### 4. API 路径

`parseRichText` = structural 扫描 + render 物化，所以同一输入下它的常数永远高于
`parseStructural`。

---

## 更实用的成本模型

工程估算时，总成本可拆解为：

```
T ≈ α · n_chars + β · n_tags + γ · n_nodes + δ · depth_max
```

`parseRichText` 再加 `+ ε · n_tokens`。

这几个派生量都被 `n_chars` 上界住，所以渐进类别仍为 Θ(n)。
但在实际运行中，**决定快慢的正是这几项**。

| 派生指标        | 反映的成本                          |
|-------------|--------------------------------|
| `n_chars`   | 基线扫描成本                         |
| `n_tags`    | 标签前缀命中、open/close/gating 分支    |
| `n_nodes`   | 对象分配、`children` 数组             |
| `depth_max` | 显式栈帧深度、cache locality          |
| `n_tokens`  | render 层物化（仅 rich text 路径）     |

---

## 一句话总结

> _n_ 始终是源码长度；不同输入之间变化的是**单位字符的工作密度** ——
> 由标签密度、节点密度、嵌套深度和 render 路径共同决定。
