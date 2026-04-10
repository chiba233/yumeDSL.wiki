# 线性时间复杂度

[Home](Home) | [性能](zh-CN-性能) | [源码位置追踪](zh-CN-源码位置追踪)

这一页说明 `parseStructural` 和 `parseRichText` 为什么都是 **Θ(n)**，_n_ 到底指什么，以及
实际运行时的常数倍率由什么决定。

下文先用一张流水线图和一个具体输入做导视，再进入形式化部分。不想看推导的读者只看
"简单导视"两小节即可。

---

## 简单导视 1：完整流水线

下面这张图按 parse.ts / resolveOptions.ts / structural.ts / scanner.ts / render.ts /
builders.ts 当前实现，把 `parseRichText("...", options)` 真正会走的每一步都列出来。
没有省略号，也没有"诸如此类"——所有出现的函数名都对应一份可定位的源码。

```mermaid
flowchart TD
  A[text + ParseOptions] --> B[parseRichText parse.ts]
  B --> C{empty text?}
  C -->|yes| Z[return empty array]
  C -->|no| D[resolveParsePipelineBase parse.ts]

  subgraph BASE[Base Resolve]
    D --> D1[buildGatingContext resolveOptions.ts]
    D --> D2[resolveBlockTags parse.ts]
    D --> D3[resolveBaseOptions resolveOptions.ts]
    D3 --> D4[resolve syntax/tagName/tracker]
  end

  D --> E[createId seed or options.createId]
  E --> F[createRenderContextFromBase parse.ts]
  F --> G[withLegacyAmbientState compat wrapper]
  G --> H[parseStructuralWithResolved structural.ts]

  subgraph STRUCT[structural.ts main path]
    H --> H1[parseNodesWithFactory]
    H1 --> H2[prepare syntax closures]
    H2 --> H3[stack = makeFrame root]
    H3 --> H4[while stack.length > 0]
    H4 --> H4A[A frame-finish branch]
    H4 --> H4B[B escape branch]
    H4 --> H4C[C inline argClose branch]
    H4 --> H4D[D unexpected endTag branch]
    H4 --> H4E[E args separator branch]
    H4 --> H4F[F tag-head branch]
    H4 --> H4G[G inline parenDepth branch]
    H4 --> H4H[H text fallback branch]
    H4F --> H5[getTagCloserType]
    H5 --> H6[findTagArgClose scanner.ts]
  end

  H1 --> I[StructuralNode array]

  subgraph SCAN[scanner.ts helpers]
    I --> I1[findBlockClose]
    I --> I2[findRawClose]
    I --> I3[findInlineClose compat-only]
  end

  I --> J[renderNodes render.ts]
  J --> J1[explicit stack traversal]
  J1 --> J2[mergeTextToken / handler dispatch]
  J2 --> J3[materializeTextTokens builders.ts]
  J3 --> J4[WeakSet hit => skip repeated materialization]
  J4 --> K[TextToken array]
```

### 完整节点说明（不缩略）

上图对应的实际执行步骤，按源码阶段完整展开如下：

1. **入口阶段（`parse.ts`）**
   - `parseRichText(text, options)` 先做空串短路：`if (!text) return []`。
   - 非空输入进入 `resolveParsePipelineBase(text, options)`。
   - 解析 `createId`：若未提供，则使用默认 `rt-${seed++}`。
   - 用 `createRenderContextFromBase(...)` 组装 render 上下文。
   - 最后通过 `withLegacyAmbientState(...)` 进入 structural + render 主链路（兼容旧 utility 对 ambient state 的依赖）。

2. **base resolve 阶段（`parse.ts` + `resolveOptions.ts`）**
   - `buildGatingContext(handlers, allowForms)`：
     - 把 handlers 按 form 拆成 inline/raw/block 分组；
     - 计算 `registeredTags`、`allowInline` 等 gating 索引。
   - `resolveBlockTags(gating.handlers, options.blockTags)`：
     - 先基于 `handler.raw` / `handler.block` 自动派生；
     - 若用户给 `options.blockTags`，对显式声明的 tag 做覆盖。
   - `resolveBaseOptions(text, options)`：
     - 解出最终 `syntax` / `tagName`；
     - 当位置追踪开启时构建或复用 `tracker`。

3. **structural 主入口（`structural.ts`）**
   - `parseStructuralWithResolved(...)` 进入 `parseNodesWithFactory(...)`。
   - `parseNodesWithFactory` 初始化：
     - 从 `syntax` 提前取出 `endTag`、`escapeChar`、`tagPrefix`、`tagOpen`、`tagClose`、`tagDivider`、`rawOpen`、`rawClose`、`blockOpen`、`blockClose`；
     - 准备 `pushNode / appendBuf / flushBuffer`、`pushChildFrame / completeChild`、`tryPushInlineChild` 等内部工具；
     - 用显式栈 `stack = [makeFrame(root)]` 启动循环（不依赖 JS 递归栈）。

4. **structural 主循环（`while (stack.length > 0)`）分支完整表**
   - A `frame.i >= frame.textEnd`：
     - inline 子帧未闭合：报 `INLINE_NOT_CLOSED` 并把头部降级回父帧文本；
     - 普通结束：`flushBuffer`，`pop`，`completeChild` 或 root 直接返回。
   - B `readEscapedSequence(...)` 命中：
     - `flushBuffer` 后 push `escape` 节点并推进 `i`。
   - C inline 帧 `argClose` 判定：
     - 先看 `tagClose`，再按 `parenDepth` 与后缀区分 `)$$` / `)%` / `)*`；
     - inline close：`flushBuffer` + `pop` + `completeChild`；
     - raw/block form：分别走 `findRawClose` / `findBlockClose` 与对应子帧流程；
     - 非法后缀则按普通字符处理。
   - D 非 inline 帧遇到 `endTag`：
     - 记 `UNEXPECTED_CLOSE` 类错误并跳过。
   - E `insideArgs && tagDivider`：
     - `flushBuffer` 后 push `separator` 节点。
   - F 标签头识别：
     - `readTagStartInfo` 命中后，用 `getTagCloserType` 判 form；
     - `getTagCloserType` 内部调用 `findTagArgClose`（root/block 级判定）；
     - 根据 form 进入 inline/raw/block 子帧，或 gating 拒绝后降级文本。
   - G inline 帧裸 `(`：
     - `parenDepth++`，继续内层配对。
   - H 兜底文本：
     - 普通字符 `appendBuf` + `i++`。

5. **scanner 辅助路径（`scanner.ts`）**
   - `findTagArgClose`：用于 `getTagCloserType` 的 form 判定；
   - `findBlockClose`：block 关闭边界搜索（自身管理嵌套深度）；
   - `findRawClose`：raw 关闭边界搜索；
   - `findInlineClose`：兼容路径（inline 主循环本身不依赖它做逐层前扫）。

6. **render 阶段（`render.ts` + `builders.ts`）**
   - `renderNodes(structuralNodes, renderCtx, "root")` 显式栈遍历 `IndexedStructuralNode`：
     - `text`：`mergeTextToken` 合并相邻文本；
     - `escape`：`readEscaped` 后输出文本 token；
     - `inline/raw/block`：查 handler 分发并产出 draft；
     - `block` 路径含 `normalizeBlockTagContent` / `consumeBlockTagTrailingLineBreak`。
   - handler 结果统一走 `appendToken`：
     - text 合并；
     - 非 text 直接 push。
   - `materializeTextTokens(children, ctx)` 在进入时先查 `WeakSet(materializedArrays)`：
     - 命中直接返回，避免重复物化同一子树（这一步是 render 层避免 O(n²) 的关键点）。

7. **输出阶段**
   - `parseRichText(...)` 最终返回 `TextToken[]`。
   - 如果走 `parseStructural(...)` 入口，则在 structural 阶段结束直接返回 `StructuralNode[]`。

这张图有几个地方值得特别留意，因为它们正是把 1.1.2 之前的 O(n²) 改成 Θ(n) 的位置：

- **分支 C 的 inline argClose 判定**完全在主循环里完成：看到 `)` 就用 `parenDepth`
  和后缀（`$$` / `%` / `*`）原地决定它是 inline close、raw form 还是 block form。
  没有任何"再前扫一次找关闭符"的步骤。1.1.2 之前这里调的是 `findInlineClose` /
  `findTagArgClose`，每层 inline 嵌套都要重扫一遍尾巴，深度 _d_ 时是 O(n·d)。
- **分支 F 里的 `findTagArgClose`** 仍然存在，但只在"碰到一个新标签头"的瞬间跑一次
  来判定 form。它的调用次数 ≤ 标签数 ≤ O(n)，每次扫描自身又是单指针前进，所以
  整体仍然线性。
- **render 层的 WeakSet 去重**保证每个 `TextToken[]` 子树最多被 `materializeTextTokens`
  完整物化一次。即使一个 handler 反复调 materialize，第二次进同一棵子树会立即
  返回，不会再走整棵树。

如果想看这张图在一段具体输入上每一步真正怎么走，请往下翻"简单导视 2"。

---

## 简单导视 2：一个具体输入的逐迭代走查

为了不靠"省略号"糊弄读者，下面把 `parseNodesWithFactory` 主循环的**每一次迭代**都列出来。
取一段同时包含标签头、inline 嵌套、文本字符、inline 关闭三连击的输入（n = 23）：

```text
索引: 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22
字符: h  i        $  $  b  (  w  o  $  $  i  (  r  l  d  )  $  $  )  $  $  !
```

默认语法下相关 token：`tagPrefix = "$$"`、`tagOpen = "("`、`tagClose = ")"`、
`endTag = ")$$"`（长度 3）。inline 帧的关闭判定先匹配 `tagClose`，再以同一 `i` 起点
匹配 `endTag`（structural.ts:539、:549）。

初始状态：`stack = [root]`，root 由 `makeFrame(text, 0, false, 0)` 构造，
`textEnd = 23`，`closingEndTag = null`。

下表中：

- **frame** 是栈顶帧（`b` / `i` 表示 inline 子帧的 `tag`，root 用 `R`）。
- **stack** 给出该次迭代开始时的整个栈（栈顶在右）。
- **i₀ → i₁** 是 `frame.i` 在本次迭代前后的值。
- **branch** 标注主循环里实际命中的源码分支（行号对应当前 structural.ts）。
- **buf / nodes** 给出这次迭代后该帧的累积状态。

| #  | frame | stack     | i₀ → i₁ | 命中分支（行号）                                                                                                                                                                                                                                                                                                                                                                                                                    | 该帧累积状态                                            |
|----|-------|-----------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| 1  | R     | [R]       | 0 → 1   | 帧未结束 (488) → escape miss (518) → closingEndTag === null，跳过 inline 关闭块 (535) → 非 inline 的 unexpected endTag miss → readTagStartInfo miss → appendBuf                                                                                                                                                                                                                                                                         | R.buf = "h"                                       |
| 2  | R     | [R]       | 1 → 2   | 同上分支，appendBuf                                                                                                                                                                                                                                                                                                                                                                                                              | R.buf = "hi"                                      |
| 3  | R     | [R]       | 2 → 3   | 同上，appendBuf                                                                                                                                                                                                                                                                                                                                                                                                                | R.buf = "hi "                                     |
| 4  | R     | [R]       | 3 → 7   | escape miss → closingEndTag null → unexpected endTag miss → `readTagStartInfo` 命中 `$$b(`：tagPrefix `$$` at 3、name `b` at 5、tagOpen `(` at 6。先调 `getTagCloserType` → `findTagArgClose` 判定为 inline form → `tryPushInlineChild` (453)：flushBuffer 把 [0,3) 作为 text 节点 "hi " 推到 R.nodes，构造子帧 `b` 并 push，子帧 `b.i = info.argStart = 7`，`b.closingEndTag = ")$$"`，`b.tagStartI = 3`，`b.argStartI = 7`。本次迭代结束时栈顶变成 `b`，下一次迭代从 `b` 开始 | R.nodes = [text "hi "]；R.buf 清空                   |
| 5  | b     | [R, b]    | 7 → 8   | escape miss → closingEndTag !== null 进入 inline argClose 块 (535)：startsWith(")", 7) → false → readTagStartInfo at 7 → 'w' 不是 tagPrefix → 落入 inline 帧的 `tagOpen` 计数分支 (`startsWith("(", 7)` → false) → appendBuf                                                                                                                                                                                                              | b.buf = "w"                                       |
| 6  | b     | [R, b]    | 8 → 9   | 同 #5 路径，appendBuf                                                                                                                                                                                                                                                                                                                                                                                                           | b.buf = "wo"                                      |
| 7  | b     | [R, b]    | 9 → 13  | escape miss → tagClose ")" miss → readTagStartInfo 命中 `$$i(`：tagPrefix at 9、name `i` at 11、tagOpen at 12。`getTagCloserType` → `findTagArgClose` 判定 inline → `tryPushInlineChild`：flushBuffer 把 "wo" 作为 text 节点入 b.nodes，push 子帧 `i`，`i.i = 13`，`i.closingEndTag = ")$$"`，`i.tagStartI = 9`，`i.argStartI = 13`                                                                                                               | b.nodes = [text "wo"]；b.buf 清空                    |
| 8  | i     | [R, b, i] | 13 → 14 | escape miss → tagClose ")" at 13 miss → readTagStartInfo at 13 → 'r' 不是 tagPrefix → tagOpen "(" miss → appendBuf                                                                                                                                                                                                                                                                                                            | i.buf = "r"                                       |
| 9  | i     | [R, b, i] | 14 → 15 | 同 #8，appendBuf                                                                                                                                                                                                                                                                                                                                                                                                              | i.buf = "rl"                                      |
| 10 | i     | [R, b, i] | 15 → 16 | 同 #8，appendBuf                                                                                                                                                                                                                                                                                                                                                                                                              | i.buf = "rld"                                     |
| 11 | i     | [R, b, i] | 16 → 19 | escape miss → tagClose ")" at 16 命中 (539)，i.parenDepth === 0 → 进入 endTag 判定 (549)：startsWith(")$$", 16) → 字符 16,17,18 = `)$$` → true → inline close 路径：flushBuffer 把 "rld" 作为 text 节点入 i.nodes → `stack.pop()` → `completeChild(i)`：closeStart=16、nextI=closeStart+endTag.length=19、把 `factory.inline("i", i.nodes, meta)` 推入 `b.nodes`，并设 `b.i = 19`。本次迭代结束时栈顶回到 `b`                                                       | i 帧消亡；b.nodes = [text "wo", inline "i"(...)]      |
| 12 | b     | [R, b]    | 19 → 22 | escape miss → tagClose ")" at 19 命中，b.parenDepth === 0 → endTag 判定：字符 19,20,21 = `)$$` → true → inline close：flushBuffer (b.buf 空，no-op) → pop → completeChild(b)：closeStart=19、nextI=22、把 `factory.inline("b", b.nodes, meta)` 推入 `R.nodes`，并设 `R.i = 22`                                                                                                                                                                  | b 帧消亡；R.nodes = [text "hi ", inline "b"(...)]     |
| 13 | R     | [R]       | 22 → 23 | escape miss → closingEndTag null，跳过 inline 关闭块 → unexpected endTag miss → readTagStartInfo miss → appendBuf                                                                                                                                                                                                                                                                                                                 | R.buf = "!"                                       |
| 14 | R     | [R]       | 23      | `frame.i >= frame.textEnd` (488) 命中 → flushBuffer 把 "!" 作为 text 节点入 R.nodes → pop → returnKind === null → `return frame.nodes`                                                                                                                                                                                                                                                                                              | R.nodes = [text "hi ", inline "b"(...), text "!"] |

主循环一共 **14 次迭代**消费了 23 个源码字符位置 + 2 次 inline pop。可以验证：

- **字符消费型迭代**（#1–#3、#5–#6、#8–#10、#13）= 9 次，恰好对应 9 个文本字符
  `h i ␠ w o r l d !`，每次 `i` 严格 +1。
- **标签头跳跃型迭代**（#4、#7）共 2 次，每次让父帧的 `i` 一步跳过整个 `$$X(`
  头部（4 字符）。这两次的 `i` 跳跃量等于 4，正好等于子帧将在自己的扫描里把这 4 个
  位置归还给"子帧消费"——所以从最终解析帧层面看仍然每个位置只属于一个帧。
- **inline 关闭迭代**（#11、#12）共 2 次，每次让 `i` 跳过 `)$$` 三个字符；同样，
  这 3 个字符在父帧重新计入"父帧消费"，与其它帧不重叠。
- **帧完成迭代**（#14）= 1 次，不消费字符。

把"父帧 push 时的 4 字符跳跃 + 子帧后续逐字符扫描"加在一起，每个源码位置在最终
解析帧层面恰好被一个帧消费一次。这正是下面形式化部分要证明的不变量。

### 同输入的辅助扫描清单

主循环之外，本输入触发了以下辅助扫描（全部来自 scanner.ts，**只在 root/block 级**调用）：

| 调用点                      | 起点 | 终点 | 扫描区间     | 跨度 |
|--------------------------|----|----|----------|----|
| `findTagArgClose`（#4 触发） | 7  | 19 | [7, 19)  | 12 |
| `findTagArgClose`（#7 触发） | 13 | 16 | [13, 16) | 3  |

第二次 `findTagArgClose` 在更内层（frame `b` 已经是 inline 子帧），但调用它的不是
inline 帧本身——是 `getTagCloserType` 在为 `$$i(` 这个**新标签**判定 form。它在物理上
位于 inline 帧上下文里，但语义上仍属于 root/block 级 form 判定，因为 `getTagCloserType`
是从 `readTagStartInfo` 触发的"对一个新出现的标签做一次性判定"。这与"在每层 inline
嵌套里前扫一遍关闭符"是两件事：前者每个标签头一次（O(标签数)），后者每个嵌套层一次
（O(深度·n) → 旧版 O(n²)）。

辅助扫描覆盖的区间总长 12 + 3 = 15 字符，与主循环消费的 23 个位置部分重叠；总工作量
保持在 `n + Σ(辅助扫描长度) = O(n)` 的范围内，与下面"形式化上界 → 单次迭代工作量上界"
小节给出的 `T_structural(n) ≤ k·n + s·n` 闭合公式一致。

### 关键观察

1. **`i` 严格单调**。所有 14 次迭代里，`frame.i` 要么不变（帧完成弹栈，#14）要么严格
   增加。没有任何分支把 `i` 拉回去。
2. **inline 关闭无前扫**。#11 / #12 命中 `)` 后，仅多做 1 次 `startsWith(")$$", i)`
   就完成 form 判定，不调用 `findInlineClose`。这是 1.1.2 把 inline 嵌套从 O(n·d)
   降到 O(n) 的关键改动。
3. **辅助扫描可枚举**。本输入只产生 2 次 `findTagArgClose`，与 inline 嵌套深度
   _无关_——它们由 root/block 级 form 判定路径触发，与"每层 inline 都跑一次前扫"
   无关。这是渐进上界保持线性的根本原因。

把这张表横向拉长到 n = 200,000 时，迭代行数与辅助扫描覆盖区间的总和都线性增长——
这就是下面形式化部分要严格证明的事。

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

## 经验常数（v1.1.9）

环境：鲲鹏 920 / aarch64 / Node v24.14.0。下面这一组是直接在当前 workspace 上重跑的，
**4 个格子全部出自同一份基准脚本**（`.tmp/bench-pos-single.mjs`），方法学完全一致：

- 输入：固定 fixture，n = 204,803 字节（≈ 200 KB）
- 每个格子 = 20 次**独立 node 进程**冷启动；进程之间不共享 JIT / heap 状态，且全程串行
  执行，没有任何并发
- 每个进程内：100 次 warmup（让 V8 把 parser 完整 tier-up，避免第 31 调用恰好命中
  优化阈值导致的双峰）→ 再跑 15 次测量取**进程内中位数**作为该进程的代表样本
- 表中的 ms = 20 个进程中位数的算术平均；ns/cu = ms × 10⁶ / n

### 全量解析 + 位置追踪开销（~200 KB，n = 204,803）

| API               | 不开追踪                   | 开追踪                    | 追踪额外开销 |
|-------------------|------------------------|------------------------|--------|
| `parseRichText`   | 25.58 ms (124.9 ns/cu) | 34.06 ms (166.3 ns/cu) | +33.2% |
| `parseStructural` | 17.75 ms (86.7 ns/cu)  | 22.61 ms (110.4 ns/cu) | +27.4% |

这一组与之前 wiki 上"30.6 / 23.3 ms"那张表数字偏低，原因是两件事一起改了：当前
workspace 已经在 1.1.9，比那张表对应的版本多吃了若干轮 render / scanner 常数优化；
同时这次的方法学（100 warmup + 15 中位数 × 20 冷进程）比旧版本"3 warmup + 20 in-process
样本一次性测完 4 个 case"更稳定，旧版的 in-process 共享 JIT 状态会让先跑的 case 略
吃亏。要复现这张表，直接 `node .tmp/bench-pos-single.mjs <target>` 即可。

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

---

## 增量解析复杂度（1.2.4+）

增量解析（`updateIncrementalInternal`，`createIncrementalSession`）遵循一套与全量
`parseStructural` 完全不同的成本模型。全量解析每次调用都是 Θ(n)；增量解析的目标是让
单次编辑的代价**正比于变更区域**而非整个文档。本节给出形式化推导。

**变量约定**

```text
n       = newSource.length          （编辑后文档总长度）
Δ       = edit.newText.length       （插入文本长度）
d_old   = edit.oldEndOffset - edit.startOffset   （被删除区间长度）
Z       = 上一快照的 zone 总数
z_dirty = 脏窗扩展后涉及的 zone 数
H       = handler 数据总量 + syntax 字段 + allowForms 元素数（parseOptions 规模）
```

下面依次分析 `updateIncrementalInternal`（`incremental.ts:898–1006`）的每一步。

### 增量更新主流程分解

```mermaid
flowchart LR
    subgraph INCR["updateIncrementalInternal 流水线"]
        direction LR
        S1["① assertValidEdit<br/>O(Δ)"]
        S2["② fingerprint check<br/>O(H) / O(1)"]
        S3["③ zone 守卫<br/>O(1)"]
        S4["④ findDirtyRange<br/>O(Z)"]
        S5["⑤ reparseDirtyWindow<br/>≤ O(n)"]
        S6["⑥ seam probe<br/>O(W_probe)"]
        S7["⑦ deferShiftZone<br/>O(Z_right)"]
        S8["⑧ assemble<br/>O(Z)"]
        S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    end

    S2 -. "指纹不匹配" .-> FB["fullRebuild Θ(n)"]
    S3 -. "空 zone / 低 zone / 尾部间隙" .-> FB
    S5 -. "预算耗尽" .-> FB
    S6 -. "签名不匹配" .-> FB
```

`updateIncrementalInternal` 可拆成七个串行阶段（加上 zone 守卫共八步）：

1. **Edit validation**（`assertValidEdit`，`incremental.ts:809–833`）：
   执行 `newSource.slice(edit.startOffset, edit.startOffset + edit.newText.length)`
   并与 `edit.newText` 做字符串比较。
   `slice` + `===` 的开销 = O(Δ)。

2. **Fingerprint check**（`buildParseOptionsFingerprint`，`incremental.ts:258–280`）：
   对 handlers shape、allowForms、syntax、tagName 做 FNV-1a hash。
   字段数量 = `|handlers keys|` + `|syntaxKeys|`(8) + `|allowForms|` + 2 个函数标识 = O(H)。
   首次调用 O(H)；`getCachedOptionsFingerprint`（WeakMap）命中时 O(1)。
   对于前一文档（`doc`），fingerprint 必然已缓存，所以上一侧为 O(1)。
   当 `options` 参数为 `undefined`（session 常见路径），直接复用旧值，O(1)。

3. **Dirty range finding**（`findDirtyRange`，`incremental.ts:707–738`）：
   一次线性扫描所有 zone 找 overlap。循环上界 = Z，每步 O(1) 比较。
   `T_dirtyFind(Z) = O(Z)`。

4. **Dirty window reparse**（`reparseDirtyWindowUntilStable`，`incremental.ts:745–803`）：
   关键路径，下一节单独分析。

5. **Seam probe**（`isSafeRightReuse`，`incremental.ts:480–528`）：
   验证右侧 zone 可安全复用。下文 §seam probe 单独分析。

6. **Lazy delta shifting**（`deferShiftZone`，`incremental.ts:635–649`）：
   对每个右侧 zone 创建一个新 Zone 对象、一次 `WeakMap.get`、一次 `WeakMap.set`、
   可选拷贝签名缓存 → 每个 zone O(1)。
   `T_shift = O(Z_right) = O(Z - z_dirty)`。

7. **Document assembly**（`incremental.ts:993`）：
   `[...leftZones, ...dirtyZones, ...rightZones]` — 数组展开 + `installLazyDocument`。
   总元素 = 最终 zone 数 ≤ Z + O(z_dirty)，所以 `T_assemble = O(Z)`。

### 脏窗重解析的摊还预算

`reparseDirtyWindowUntilStable`（`incremental.ts:745–803`）是增量路径上唯一可能
放大到 O(n) 的环节。

**不变量 1：每轮扩展恰好多纳入 1 个 zone。**
循环体（`incremental.ts:767–801`）在右边界未稳定时执行
`nextDirtyTo += 1`（`incremental.ts:801`），即每轮扩展 1 个 zone。设扩展次数为 k，则
k ≤ Z（最多把所有 zone 都纳入脏窗）。

**不变量 2：每轮重解析的窗口字节 = dirtyEndNew − dirtyStartNew。**
每轮解析的 slice 长度 = `reparsedWindowSize`，并累加到
`nextCumulativeReparsedBytes`（`incremental.ts:773`）。

窗口是单调递增的（每轮右端多一个 zone），设第 i 轮窗口宽度 W_i。
各轮总开销：

```text
Σ_{i=1}^{k} W_i
```

最坏情况下 W_i 可以逐轮递增，导致 Σ 趋于二次方——这正是 budget 守卫要防止的。

**不变量 3：`cumulativeBudget = Math.max(newSource.length * 2, 1024)`**
（`incremental.ts:947`）。

`nextCumulativeReparsedBytes > cumulativeBudget` 时
（`incremental.ts:774`），函数立即返回 `budgetExceeded = true`，
调用方（`incremental.ts:970`）执行 `fullRebuild()`——即 `parseIncremental(newSource)`，
复杂度 Θ(n)。

因此存在两条路径：

```text
路径 A（budget 未耗尽）：Σ W_i ≤ 2n  →  T_reparse ≤ O(n)
路径 B（budget 耗尽）  ：fallback to full rebuild  →  T_fullRebuild = Θ(n)
```

**结论：** `T_reparse ≤ O(n)` 在所有情况下成立。

### Seam probe 的有界成本

`isSafeRightReuse`（`incremental.ts:480–528`）在右侧 zone 非空时执行。

**Probe 窗口宽度：** 取
`probeZoneCount = min(RIGHT_REUSE_PROBE_ZONES, |oldRightZones|) = min(2, |oldRightZones|)`，
`probeWindowZoneCount = min(|oldRightZones|, probeZoneCount + RIGHT_REUSE_PROBE_EXTRA_ZONES)`
= 最多 3 个 zone（`incremental.ts:329–330`）。

probe 重解析的 slice 长度 = `probeEndOld − probeStartOld`（映射到 newSource 偏移），
即 probe 窗口覆盖的 3 个 zone 在旧文档中的总跨度 W_probe。

**Signature 比对：**
- budget = `RIGHT_REUSE_PROBE_SIGNATURE_NODE_BUDGET = 4096`（`incremental.ts:332`）。
- 每个节点调用 `nodeSignature`（`incremental.ts:409–451`），其中文本内容使用
  `hashTextBounded`（`incremental.ts:375–376`），底层为
  `fnvFeedStringBounded`（`hash.ts:36–49`）：只取首 `BOUNDED_HEAD=32` 字符和
  尾 `BOUNDED_TAIL=32` 字符，最多 64 字符 → O(1) 每节点。
- 签名预算耗尽 → 返回 `ok: false` → 调用方 full rebuild。
- 总签名比对开销 ≤ O(4096) = O(1)（常数上界）。

**Probe 重解析开销：**
W_probe 由 3 个 zone 的宽度决定。绝大多数文档中 zone 宽度远小于 n，所以 probe 开销
远小于 n。但如果文档仅有极少巨型 zone（极端情况），W_probe 可接近 n。即便如此，
probe 重解析的字节数也计入 `probeSliceBytes` 且受 `cumulativeBudget` 约束——
不会突破 O(n) 上界。

```text
T_probe ≤ O(W_probe) + O(4096)
        ≤ O(W_probe)
        ≤ O(n)            （最坏；典型 ≪ n）
```

### 快照克隆成本

`cloneParseOptions`（`incremental.ts:173–199`）在每次 `updateIncrementalInternal`
调用时最多执行一次。

- 顶层展开 `{ ...options }` = O(|fields|) = O(1)（字段数固定）。
- `cloneHandlersSnapshot`（`incremental.ts:154–166`）：遍历 handlers keys，
  每个 key 做一次 `cloneSnapshotValue`（结构化深拷贝）。总开销 = O(H)。
- `syntax`、`tagName`、`allowForms` 各做浅拷贝 / 数组展开 → O(H)。

**Session 路径优化：** 在 `createIncrementalSession` 中，`applyEdit` 的 `nextOptions`
参数通常为 `undefined`（用户不改配置），此时
`const nextParseOptionsSnapshot = options ? cloneParseOptions(options) : doc.parseOptions`
（`incremental.ts:916`）直接复用旧快照，**不发生克隆**。

```text
T_clone = O(H)    （H 独立于 n，且常见路径为 O(1)）
```

### Lazy delta 平移的成本模型

`deferShiftZone`（`incremental.ts:635–649`）创建新 Zone 对象并把 delta 累积到
`zonePendingDeltaMap`（WeakMap）。操作序列：

```text
1. WeakMap.get(zone)       → O(1)
2. 创建 Zone 字面量         → O(1)
3. WeakMap.set(newZone, δ) → O(1)
4. 复制签名缓存（可选）       → O(1)
```

每个右侧 zone 恒定开销 → `T_shift = O(Z_right)`。

**物化（`materializeZone`，`incremental.ts:653–664`）** 在消费者首次访问
`doc.tree` 或 `doc.zones` 时按需触发。它对每个待物化 zone 调用 `shiftNode`
（`incremental.ts:577–614`），后者使用**显式栈**（`incremental.ts:579`）迭代
遍历所有子节点，开销 = O(该 zone 内节点数)。

全部 zone 物化总开销 = O(全文档节点数) = O(n)。但此开销是 **lazy** 的：

- 如果消费者只读 `doc.source`（常见的"仅需文本"路径），物化成本 = 0。
- 如果消费者在连续 k 次编辑后才读 `doc.tree`，累积 delta 在一次物化中一并应用——
  k 次编辑仍只付 O(n) 物化成本，而非 k·O(n)。

```text
T_materialize_total = O(n)    （lazy，一次性，跨编辑摊还）
```

### 闭合公式

将各阶段合并：

```text
T_edit(n, Δ, Z, H)
    ≤ T_validate(Δ) + T_fingerprint(H) + T_dirtyFind(Z)
      + T_reparse(n) + T_probe(n) + T_shift(Z) + T_assemble(Z)
    ≤ O(Δ) + O(H) + O(Z) + O(n) + O(n) + O(Z) + O(Z)
    = O(n + Z + H)
```

因为 Z ≤ n（zone 数不超过文档长度）、H 独立于 n：

```text
T_edit(n) ≤ O(n)      （最坏情况，被 reparse budget 或 full-rebuild fallback 支配）
```

**典型局部编辑**时，reparse budget 不会被触发，脏窗宽度 W_dirty 远小于 n：

```text
T_edit_typical ≤ O(W_dirty + Z_right + H)
```

其中 W_dirty 正比于编辑局部性（与 n 无关），Z_right 个 zone 的 lazy shift 各 O(1)。
对于光标附近的单字符插入，W_dirty 通常为几百字节级别，Z_right ≈ Z，
H 在 session 路径为 O(1) → 整体亚线性。

### Zone 数量与增量开销的权衡（1.2.4+）

上面的闭合公式清楚地表明：`findDirtyRange`、`deferShiftZone`、`assemble`
三步的开销都是 **O(Z)**。Z 越大，这些"骨架开销"占总时间的比例就越高。
当编辑局部性很好（W_dirty ≪ n）时，Z 反而成为主导项。

**Zone 切分改变了 Z 的来源。** 1.2.4 之前，Z 完全由文档中 `raw` / `block`
节点（"硬 zone breaker"）的分布决定。1.2.4 引入 `softZoneNodeCap`
（默认 64，`zones.ts:30`）后，非 breaker 节点每累积到上限就切出一个新 zone。
因此：

```text
Z ≈ N_breaker + ⌈N_nonbreaker / softNodeCap⌉
```

其中 `N_breaker` 是 raw/block 节点数，`N_nonbreaker` 是 text/inline/escape/separator
节点数。同一篇文档，`softNodeCap` 越小 → Z 越大 → 脏窗更窄（W_dirty ↓）但
骨架开销更高（Z ↑）。

**实测数据（1 MB 文档，鲲鹏 920，Node v24.14.0，头部单字符替换）：**

| zone 数 | 来源 | 增量 median | 全量 | 加速比 | 说明 |
|---------|------|-----------|------|--------|------|
| 264 | 纯 inline，softCap=64 | ~12 ms | ~127 ms | **~10×** | 甜区 |
| 1 571 | 稀疏 raw（每 50 行） | ~12 ms | ~130 ms | **~10×** | 甜区 |
| 3 757 | 中等 raw（每 20 行） | ~15 ms | ~130 ms | ~9× | 仍良好 |
| 7 015 | 密集 raw（每 10 行） | ~19 ms | ~130 ms | ~7× | 骨架开销上升 |
| 17 871 | 超密集 raw（每 3 行） | ~38 ms | ~136 ms | ~3.5× | Z 占主导 |

> 头部编辑是最坏方向（Z_right ≈ Z），尾部编辑更快。

**甜区：几百到几千 zone。** 在此范围内，脏窗足够窄而骨架开销尚可忽略，
能拿到 ~10× 加速。超过万级后，骨架开销（主要是 `findDirtyRange` 的线性扫描和
`deferShiftZone` 的逐 zone 创建）吃掉了大部分收益。

这就是为什么 `SOFT_ZONE_NODE_CAP` 默认值为 64 而非更小——它在典型文档上
把 Z 控制在几百到几千的范围，正好落在甜区。

### 低 zone 守卫（1.2.4+）

当 `prevZones.length ≤ 1`（`incremental.ts:942`）时，增量路径没有可复用的
zone 分界点——脏窗就是整篇文档。此时增量路径的 `findDirtyRange` + `seam probe` +
`assemble` 开销纯属浪费。

1.2.4 在 `updateIncrementalInternal` 入口加了守卫：`prevZones.length ≤ 1`
直接走 `fullRebuild()`，跳过整个增量管线。这保证了单 zone 文档（纯文本、
纯 inline、无 handler 等场景）**不会比裸全量更慢**。

### Session 自适应策略的复杂度

`createIncrementalSession`（`incremental.ts:1063–1247`）在
`updateIncrementalInternal` 之上增加自适应策略层。

**`applyEdit`（`incremental.ts:1180–1240`）的策略门控：**

```text
1. strategy === "full-only"                         → runRebuild   O(1) 判断
2. strategy === "auto" && editRatio > maxEditRatio   → runRebuild   O(1) 判断
3. strategy === "auto" && preferFullMode && cooldown  → runRebuild   O(1) 判断
4. 否则：tryUpdateIncrementalInternal                → 正常增量路径
```

每条分支内部的额外操作：

- `editRatio` 计算（`incremental.ts:1190–1192`）：2 次减法 + 1 次除法 = O(1)。
  `maxEditRatioForIncremental` 默认 0.2（`incremental.ts:1089–1091`）。
- 计时：2 次 `now()` 调用 = O(1)。
- `recordBounded`（`incremental.ts:1112–1116`）：向有界数组 push + 可能的 shift。
  数组长度 ≤ `sampleWindowSize`（默认 24，`incremental.ts:1084`）。
  push = O(1)；shift = O(sampleWindowSize) = O(24) = O(1)。

**`maybeAdaptPolicy`（`incremental.ts:1148–1175`）：**

- `average(fallbackMarks)`：遍历 ≤ sampleWindowSize 元素 → O(24) = O(1)。
- `average(incrementalDurations)` 和 `average(fullDurations)` 同理。
- 仅在 `incrementalDurations.length ≥ minSamplesForAdaptation`（默认 6）时执行。
- 若 fallback rate > `maxFallbackRate`（默认 0.35）或增量均值 > 全量均值 ×
  `switchToFullMultiplier`（默认 1.1），进入 `enterFullPreference`（O(1)）。

```text
T_session_overhead = O(sampleWindowSize) = O(1)   （常数，独立于 n）
T_session_edit = T_edit + O(1) = 与裸 updateIncremental 相同渐近类
```

### 与全量解析的对比

| 操作 | 最坏 | 典型（局部编辑） | 说明 |
|------|------|----------------|------|
| `parseIncremental`（首次） | Θ(n) | Θ(n) | 等价于 `parseStructural` + `buildZones` |
| `updateIncremental`（增量） | O(n) | O(W_dirty) | 最坏退化到 full rebuild |
| `session.applyEdit` | O(n) | O(W_dirty) | 加 O(1) 策略开销 |
| 物化 `doc.tree` | O(n) | O(n) | lazy delta 一次性应用 |

关键区分：

- **首次解析**没有旧快照可复用，必须扫全文 → Θ(n)。
- **增量更新**在局部编辑时只重解析脏窗，Z_right 个 zone 的 shift 各 O(1)
  → 实际开销远低于 n。
- **物化**是 lazy 的：多次编辑只在消费者读 tree/zones 时一次性付 O(n)，
  不读则不付。
- **Session 开销**是纯常数——不论文档多长，策略门控和采样都在 O(1) 内完成。

### 最坏输入模型

三个与增量解析特有的最坏轴：

**1. 最坏脏窗扩展：每次扩展都刚好不稳定**

构造方式：每个 zone 的右边界在编辑后恰好与下一个 zone 的解析结果不一致，
导致 `reparsedEnd ≠ dirtyEndNew`（`incremental.ts:793`），每轮扩展 1 个 zone。

设 Z 个 zone 全部被纳入脏窗，第 i 轮窗口宽度 W_i 单调递增。
若无 budget 守卫，总成本 = Σ W_i = O(Z · W_max) → 可达 O(n²)。

但 `cumulativeBudget = max(2n, 1024)`（`incremental.ts:947`）保证
Σ W_i ≤ 2n 后立即 bail out：

```text
路径 A：Σ W_i ≤ 2n              → T ≤ O(n)
路径 B：Σ W_i > 2n → full rebuild → T = Θ(n)
```

结论：脏窗扩展的最坏开销 = O(n)，不会出现二次方。

**2. 最坏 seam probe：巨型 zone 使 probe 窗口接近 n**

构造方式：文档只有 1–3 个 zone（如一段超长纯文本），probe 窗口
`probeEndOld − probeStartOld` 接近 n。

> **1.2.4 注：** 低 zone 守卫（`prevZones.length ≤ 1`，`incremental.ts:942`）
> 会在 zone 数 ≤ 1 时直接走全量重建，跳过增量路径。因此"仅 1 个巨型 zone"
> 的极端情况在实践中不再命中 seam probe——而是在守卫处就被截断。但若 zone 数 = 2–3，
> probe 窗口仍可能很大。

probe 重解析开销 = O(n)，签名比对 ≤ O(4096) = O(1)。

即使 probe 重解析了整个文档，`probeSliceBytes` 仅是信息上报
（`incremental.ts:988`），不累加到 `cumulativeReparsedBytes`——但 probe
重解析本身就是对 newSource 子串的全量 parse，开销 Θ(W_probe)。
在 W_probe → n 时，probe 开销 = O(n)，与 full rebuild 同量级。

此情景下增量解析不比全量快——但也不比全量慢（O(n) vs Θ(n)）。
这是合理的退化：zone 太少意味着文档结构缺乏可复用的分界点。

**3. 最坏 fingerprint 失配：每次编辑都带新 options**

构造方式：每次 `applyEdit` 传入一个 handlers/syntax/allowForms 不同的 options，
使 `previousOptionsFingerprint !== nextOptionsFingerprint`
（`incremental.ts:935`），直接触发 `fullRebuild()`。

每次 full rebuild = `parseIncremental(newSource)` = Θ(n)。
这是**设计预期行为**——options 变化意味着解析规则改变，旧 zone 不可信，
必须重建。Session 的 `maybeAdaptPolicy` 会检测到高 fallback rate 并切换
到 full-only 策略（`incremental.ts:1155`），避免无意义的增量尝试开销。
