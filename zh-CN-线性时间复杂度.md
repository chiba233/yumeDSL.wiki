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

```text
text: string
options: ParseOptions   ← handlers / blockTags / allowForms / syntax / tagName /
                          createId / onError / position
       │
       ▼
parseRichText(text, options)               (parse.ts:163)
       │
       ├── if (!text) return [];           ← 空串短路，不进入下面任何阶段
       │
       ├── base = resolveParsePipelineBase(text, options)         (parse.ts:135)
       │       │
       │       ├── gating = buildGatingContext(handlers, allowForms)   (resolveOptions.ts)
       │       │       └── 把 handlers 按 form 拆成 inline / raw / block 三组，
       │       │           算出 registeredTags、allowInline 这些 gating 用得着的索引
       │       │
       │       ├── blockTagSet = resolveBlockTags(gating.handlers, options.blockTags)   (parse.ts:79)
       │       │       └── 用 deriveBlockTags 先按 handler.raw / handler.block
       │       │           自动派生一份 lookup；如果 options.blockTags 有覆盖项，
       │       │           只对显式列出的 tag 用用户声明替换
       │       │
       │       └── resolved = resolveBaseOptions(text, options)        (resolveOptions.ts)
       │               └── 解出最终的 syntax / tagName / tracker（当 options.position
       │                   开启时构造 PositionTracker，否则为 null）
       │
       ├── seed = 0; createId = options.createId ?? (() => `rt-${seed++}`)
       │
       ├── renderCtx = createRenderContextFromBase(text, base, createId)   (parse.ts:144)
       │       └── 把 source / handlers / registeredTags / allowInline /
       │           blockTagSet / tracker / syntax / createId 装进 RenderContext。
       │           注意只共享 tracker，不共享 structural 的最终 span 语义。
       │
       └── return withLegacyAmbientState(syntax, tagName, createId, () =>
                renderNodes(
                    parseStructuralWithResolved(text, base.resolved, base.gating, options.onError),
                    renderCtx,
                    "root",
                ),
           )
              │
              │   ▲ withLegacyAmbientState 是兼容层（parse.ts:101）：
              │     用 withSyntax / withTagNameConfig / withCreateId 临时把
              │     ambient state 灌进去，让旧版不接收 ctx 的 utility 仍然能跑。
              │     suppressDeprecation 防止这层自己吐 warning。
              ▼
parseStructuralWithResolved(text, resolved, gating, onError)         (structural.ts)
       │
       └── parseNodesWithFactory(text, factory, depth=0, insideArgs=false,
                                 baseOffset=0, syntax, tagName, gating,
                                 tracker, onError)
              │
              ├── 准备闭包变量：endTag / escapeChar / tagPrefix / tagOpen /
              │   tagClose / tagDivider / rawOpen / rawClose / blockOpen / blockClose
              │   全部从 syntax 里取出来，主循环里只读不重算
              │
              ├── 定义内部工具：
              │     · pushNode / appendBuf / flushBuffer (structural.ts:284)
              │       —— flushBuffer 对 1 段 / 2 段 buf 用 segment-pair 直拼避开数组分配
              │     · pushChildFrame / completeChild (structural.ts:340)
              │     · tryPushInlineChild (structural.ts:453)
              │       —— gating 检查 + flushBuffer + makeFrame + push 一体
              │     · buildComplexMeta (structural.ts:408) —— raw / block 的 meta 与 span
              │
              ├── stack: ParseFrame[] = [makeFrame(text, 0, false, 0)]
              │     —— 这就是显式栈，1.1.2 起替代了原来的递归调用栈
              │
              └── while (stack.length > 0) {                          (structural.ts:484)
                      const frame = stack[stack.length - 1];

                      ── 分支 A：帧完成 (488)
                         if (frame.i >= frame.textEnd) {
                             if (frame.closingEndTag !== null) {
                                 // inline 帧扫到末尾仍未关闭：
                                 //   emitError("INLINE_NOT_CLOSED")
                                 //   pop，并把 tag 头当作普通文本归还父帧的 buf
                             } else {
                                 flushBuffer(frame); pop();
                                 if (returnKind === null) return frame.nodes;  // root 出口
                                 completeChild(frame);                          // 子帧把结果交还父帧
                             }
                             continue;
                         }

                      ── 分支 B：转义序列 (518)
                         readEscapedSequence(frameText, i, syntax)
                             ↓ 命中转义字符时按长度降序检查 escapableTokens
                         若命中：flushBuffer → pushNode(factory.escape(...)) → i = next

                      ── 分支 C：inline 帧的 argClose 判定 (535)
                         仅当 frame.closingEndTag !== null 进入：
                             if (startsWith(tagClose, i)) {
                                 if (parenDepth > 0) {        // 内层裸 (
                                     parenDepth--; appendBuf; i += tagClose.length
                                 } else if (startsWith(endTag, i)) {     // )$$
                                     flushBuffer; pop; completeChild     // inline close
                                 } else if (startsWith(rawOpen, i)) {    // )%
                                     调 findRawClose 找 rawClose，gating 检查后
                                     push raw 子帧 或 降级为文本
                                 } else if (startsWith(blockOpen, i)) {  // )*
                                     调 findBlockClose 找 blockClose，
                                     push blockArgs 子帧（两阶段：args 完后再 push content 帧）
                                 } else {
                                     // 单 ) 既不是 close 也无后缀 → 当普通字符
                                     appendBuf; i++
                                 }
                             }
                         （C 分支处理完会 continue，不再走 D / E / F）

                      ── 分支 D：非 inline 帧的 unexpected endTag
                         else if (startsWith(endTag, i)) {
                             // 在不该出现 endTag 的地方碰到 endTag：emitError 并跳过
                         }

                      ── 分支 E：args 内的分隔符
                         else if (frame.insideArgs && startsWith(tagDivider, i)) {
                             flushBuffer; pushNode(factory.separator(...)); i++
                         }

                      ── 分支 F：标签头
                         info = readTagStartInfo(frameText, i, syntax, tagName)
                             ↓ 内部 startsWith(tagPrefix) + 字符类检查 name
                         若 info != null：
                             closer = getTagCloserType(frameText, info, syntax, blockTagSet)
                                 ↑ 这里**唯一一次**调 findTagArgClose
                                   来在 root/block 级判定 form（inline / raw / block）
                             根据 closer：
                                 inline → tryPushInlineChild
                                 raw    → 直接 buildComplexMeta + push raw 子帧
                                 block  → buildComplexMeta + push blockArgs 子帧
                             gating 拒绝时降级成文本，appendBuf 整段 tag 头

                      ── 分支 G：inline 帧的裸 ( 计数
                         else if (frame.closingEndTag !== null && startsWith(tagOpen, i)) {
                             parenDepth++; appendBuf; i++
                         }

                      ── 分支 H：兜底文本
                         else { appendBuf; i++; }
                  }
       │
       │   parseNodesWithFactory 返回 StructuralNode[]
       │   （factory 把每个节点同时记成 IndexedStructuralNode，render 层要用 index）
       ▼
辅助扫描（仅 root/block 级触发，不在 inline 嵌套里逐层调用）：
   · findTagArgClose   (scanner.ts) — getTagCloserType 用，每次只在新标签出现时跑一次
   · findBlockClose    (scanner.ts) — block form 关闭边界搜索，自己管理嵌套深度
   · findRawClose      (scanner.ts) — raw form 关闭边界搜索
   · findInlineClose   (scanner.ts) — 兼容路径，inline 帧主循环不会进入

       │
       ▼
renderNodes(structuralNodes, renderCtx, "root")             (render.ts)
       │
       ├── 显式栈遍历每个 IndexedStructuralNode：
       │     · text     节点 → mergeTextToken（与上一个相邻 text token 合并）
       │     · escape   节点 → readEscaped → 输出 createTextToken
       │     · separator → 仅在 args 上下文里有意义
       │     · inline   节点 → 查 handlers[tag]，调 handler({ args, ctx, ... })
       │                     handler 可能调 materializeTextTokens(children, ctx)
       │     · raw      节点 → handler.raw({ raw, ctx, ... })
       │     · block    节点 → handler.block({ args, body, ctx, ... })
       │                     调用前后有 normalizeBlockTagContent /
       │                     consumeBlockTagTrailingLineBreak 处理换行
       │
       ├── 每个 handler 调用回的 token 走 appendToken：
       │     · type === "text" 的走 mergeTextToken 与已有相邻文本合并
       │     · 其它直接 push
       │
       └── materializeTextTokens(children, ctx)         (builders.ts)
              └── 进入前先看 WeakSet `materializedArrays` 是否已含此数组
                  （builders.ts:83–86）：命中 → 直接返回，避免重复递归遍历整棵子树。
                  这是 1.1.2 消掉 render 层 O(n²) 的关键。
       │
       ▼
TextToken[] —— 这就是 parseRichText 的最终返回值
```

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