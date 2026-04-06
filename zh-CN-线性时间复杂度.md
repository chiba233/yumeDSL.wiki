# 线性时间复杂度

[Home](Home) | [性能](zh-CN-性能) | [源码位置追踪](zh-CN-源码位置追踪)

这一页说明 `parseStructural` 和 `parseRichText` 为什么都是 **Θ(n)**，_n_ 到底指什么，以及
实际运行时的常数倍率由什么决定。

---

## 核心结论

从 `1.1.2` 起，两条解析入口的最坏路径均为 **Θ(n)**：

| API               | 最坏路径 | 原因                                                                                                  |
|-------------------|------|-----------------------------------------------------------------------------------------------------|
| `parseStructural` | Θ(n) | 单个扫描指针 `i` 的 `while` 主循环；没有逐层前扫                                                                     |
| `parseRichText`   | Θ(n) | `parseStructural` Θ(n) + render traverse Θ(n) = Θ(n)；若 handler 进一步调用 materialize helper，这些附加步骤也保持线性 |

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
  和内层 inline 段（`findInlineClose`）。对单次 `findBlockClose` 调用而言，扫描指针始终单调前进，
  不会重新引入逐层回退前扫，因此其总工作量仍为 O(n)。

---

## 形式化上界

"每个字符只扫一次"这个直觉需要更紧的表述。以下是直接从源码推导的证明框架。

### 不变量：在最终解析帧层面，每个源码位置恰好被一个帧消费

structural parser（`parseNodesWithFactory`）维护一个显式 `stack: ParseFrame[]`。
主循环 `while (stack.length > 0)` 的每次迭代恰好做以下之一：

1. **帧完成** — `frame.i >= frame.textEnd`：弹栈（不消费字符）。
2. **字符消费** — 所有其他分支：`frame.i` 至少前进 1。

inline 子帧从 `info.argStart` 开始，与父帧共享 `textEnd`；子帧完成时 `completeChild` 把
`parent.i` 设为 `closeStart + endTag.length`，跳过子帧已消费的区间。raw / block 子帧在
`[contentStart, closeStart)` 上操作，与父帧不重叠。因此在 **`parseNodesWithFactory` 的最终解析帧层面**，
每个源码字符位置恰好被一个帧消费。

注意：这一定义不包含 `findTagArgClose` / `findBlockClose` / `findInlineClose` 等辅助边界扫描；
它们会额外访问源码，但不会改变整体 Θ(n) 结论。

### 主循环迭代次数上界

对 `parseNodesWithFactory` 的主 `while` 循环而言：

- 字符消费型迭代次数 ≤ n（在最终解析帧层面，每个位置只被一个帧消费一次）。
- 帧完成型迭代次数 = 弹栈次数 = 入栈次数。
  每次入栈至少对应一个合法标签头，入栈次数因此也是 O(n)。

所以，**主循环本身**的迭代次数为 O(n)。

再加上 root / block 级 form 判定与 block/raw 关闭边界搜索等辅助扫描，`parseStructural`
整体仍满足：

```text
T_structural(n) ≤ C₁ · n
```

其中 `C₁` 是与语法 token 集、输入形状和实现分支有关的常数，但与 `n` 无关。

### 单次迭代工作量上界

每次迭代执行一组固定的 `startsWith` 级联检查（详见下面的[单字符分支预算](#单字符分支预算k)）。
默认语法下最坏情况是 _k_ ≈ 15 次 `startsWith` 调用，每次 O(1)（所有语法 token 为定长 1–3 字符）。

此外，root/block 级标签会做一次 `findTagArgClose` 前扫来判定 form。该前扫与后续实际解析
在区间上可能重叠，因此 structural 的总工作量不能简单表述为“每个字符只访问一次”；但这些额外扫描
仍然只带来与输入长度成正比的常数倍开销，不改变 Θ(n) 结论。

### 闭合公式

组合三个部分，可写成：

```text
T_structural(n) ≤ k · n + s · n
                = C₁ · n
```

其中：

- `k` 表示主循环单字符分支预算（默认语法下经验上约为 3–15）。
- `s` 表示 root / block 级 form 判定、block/raw 关闭边界搜索等辅助扫描带来的摊还常数。

因此 `C₁ = k + s` 是一个与实现和输入形状有关、但与 `n` 无关的常数。

render 层的核心遍历（`renderNodes`）对每个 `IndexedStructuralNode` 恰好访问一次。
若 handler 进一步调用 `materializeTextTokens`，则在 WeakSet 命中去重的前提下，
每个 `TextToken[]` 子树至多被完整物化一次。

在固定 handler 实现且单次 handler 输出规模受输入线性约束时，有 `nodes ≤ O(n)`、`tokens ≤ O(n)`：

```text
T_render(n) ≤ C₂ · n
```

因此：

```text
T_parseRichText(n) = T_structural(n) + T_render(n) ≤ (C₁ + C₂) · n = C · n
```

这就是形式化的 **T(n) ≤ C · n** 闭环。

---

## 最坏输入模型

常数 _C_ 不是均匀的——不同输入形状压测不同分支。以下是三个最坏轴及其对应的具体输入。

### 1. 最大分支密度：转义前缀轰炸

```text
\z\z\z\z\z\z\z\z\z\z...
```

每个 `\` 触发转义前缀命中路径。`readEscapedSequence` 匹配到转义字符后，按长度降序检查全部
9 个 `escapableTokens`（默认语法：`)$$`、`)%`、`)*`、`%%`、`**`、`(`、`)`、`|`、`\`）。
由于 `z` 不以任何 token 开头，9 个全部 miss，`\` 被当作普通字符（不构成转义）。
这是单字符分支计数最高的输入：**k ≈ 12–15**。

合法转义如 `\(\(\(\(...` 在第 6 次检查才命中 `(`（前 5 个长 token 不以 `(` 开头），
单次 `\` 的开销稍低但仍可观。

两种情况下都没有回退扫描——指针每次迭代仍至少前进 1，因此总工作量仍保持线性。

### 2. 最大栈深度：纯 inline 嵌套

```text
$$a($$a($$a($$a($$a($$a(x)$$)$$)$$)$$)$$)$$
```

每个 `$$a(` 向显式栈 push 一帧。默认语法下最小标签开销 4 字符（`$$` + 1 名字字符 + `(`），
所以最大栈深度 ≤ n/4。`1.1.2` 起使用数组栈而非调用栈，**任意深度都不会爆栈**，只受堆内存限制。

[性能](zh-CN-性能)页的 5000 万层压力测试已实证。

### 3. 最大 form 判定开销：root 级 inline 标签密铺

```text
$$a(x)$$$$a(x)$$$$a(x)$$$$a(x)$$...
```

所有标签处于 root 级，每个都触发 `getTagCloserType` → `findTagArgClose`。form 判定扫描与
后续子帧解析覆盖的区间重叠，因此这些区域会承担额外的常数倍线性开销；但这不会改变 Θ(n) 结论。

### 综合最坏

没有任何单一输入能同时最大化这三个轴（密标签挤占了转义轰炸的空间；深嵌套减少了 root 级 form
判定的次数）。实际最坏情况总是三者之间的权衡，总量始终在 C · n 以内。

---

## 单字符分支预算（_k_）

主循环在每个字符位置 `i` 执行固定的级联检查。以下是从源码（structural.ts 第 484 行起）
精确计数的完整序列：

| 步骤 | 检查内容                                                                    | 调用次数  | 触发条件                               |
|----|-------------------------------------------------------------------------|-------|------------------------------------|
| 1  | 帧结束：`frame.i >= frame.textEnd`                                          | 1 次比较 | 始终                                 |
| 2  | 转义：`readEscapedSequence` → `startsWith(escapeChar)`                     | 1 次   | 始终                                 |
| 2b | escapable 扫描（仅转义字符命中时）                                                  | ≤ E 次 | E = `escapableTokens.length`（默认 9） |
| 3  | inline argClose：`startsWith(tagClose)`                                  | 1 次   | 仅 inline 帧                         |
| 3b | 后缀判定：`startsWith(endTag)`、`startsWith(rawOpen)`、`startsWith(blockOpen)` | ≤ 3 次 | tagClose 命中 + parenDepth = 0       |
| 4  | 意外 endTag：`startsWith(endTag)`                                          | 1 次   | 仅非 inline 帧                        |
| 5  | 分隔符：`startsWith(tagDivider)`                                            | 1 次   | 仅 `insideArgs`                     |
| 6  | 标签头：`readTagStartInfo` → `startsWith(tagPrefix)` + 字符类检查                | 1+ 次  | 始终（前面未命中时）                         |
| 7  | 括号追踪：`startsWith(tagOpen)`                                              | 1 次   | inline 帧且无标签匹配                     |

**按输入类型汇总**（默认语法，E = 9）：

| 输入类型         | 典型 _k_    | 走过的路径                                                  |
|--------------|-----------|--------------------------------------------------------|
| 纯文本（无语法字符）   | **3–4**   | escape miss → endTag miss → tagPrefix miss → appendBuf |
| 常规富文本        | **4–6**   | 偶尔命中标签，增加 gating + form 检查                             |
| dense inline | **5–8**   | 频繁命中 tagClose / tagPrefix                              |
| 转义前缀密集       | **12–15** | escape char 命中 → 全部 E 个 token 扫描 → 继续后续检查              |

所以 `T(n) = O(k · n)`，**k ≈ 3–15** 取决于输入形状。对主流场景（常规富文本），k ≈ 4–6。

---

## _n_ 的定义

```text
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

数据为 5 次独立进程运行（每次包含 50 次内部采样）的平均值。

| 操作                | 耗时       | 量级说明                                   |
|-------------------|----------|----------------------------------------|
| `printStructural` | ~2.00 ms | ~10.0 ns/char — Θ(节点文本总长)              |
| `buildZones`      | ~0.74 ms | Θ(顶层节点数)；此基准中 6,321 个节点产出 1,897 个 zone |
| `walkTokens`      | ~0.50 ms | Θ(token 总数)；9,165 次访问                  |

`buildZones` 只遍历顶层 `StructuralNode[]` 数组（zones.ts），成本跟顶层节点数成正比，不直接
跟源码长度挂钩。上面折算出的 ~3.7 ns/char 是这组基准下的派生值，不应外推到节点/字符比差异较大的
输入上。

这些常数和具体机器、具体基准绑定，不同组之间不能横向比较。

### 工具函数的栈安全说明

两条解析入口（`parseStructural`、`parseRichText`）和 `materializeTextTokens` 已全部改为
显式栈迭代（`while` + 手动栈）。**所有**工具函数也已改为显式栈迭代：

| 函数                | 递归方式                 | 栈安全？ |
|-------------------|----------------------|------|
| `printStructural` | 显式栈迭代（`while` + 手动栈） | 是    |
| `walkTokens`      | 显式栈迭代（`while` + 手动栈） | 是    |
| `mapTokens`       | 显式栈迭代（`while` + 手动栈） | 是    |

对典型文档深度（几百层以内）没有影响。即使在达到数万层的病理输入时也不会溢出。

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

```text
T ≈ α · n_chars + β · n_tags + γ · n_nodes + δ · depth_max
```

`parseRichText` 再加 `+ ε · n_tokens`。

这几个派生量都被 `n_chars` 上界住，所以渐进类别仍为 Θ(n)。
但在实际运行中，**决定快慢的正是这几项**。

| 派生指标        | 反映的成本                       |
|-------------|-----------------------------|
| `n_chars`   | 基线扫描成本                      |
| `n_tags`    | 标签前缀命中、open/close/gating 分支 |
| `n_nodes`   | 对象分配、`children` 数组          |
| `depth_max` | 显式栈帧深度、cache locality       |
| `n_tokens`  | render 层物化（仅 rich text 路径）  |

---

## 总结

> _n_ 始终是源码长度；不同输入之间变化的是**单位字符的工作密度** ——
> 由标签密度、节点密度、嵌套深度和 render 路径共同决定。