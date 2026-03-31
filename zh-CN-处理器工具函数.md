# 处理器工具函数

[编写标签处理器](zh-CN-编写标签处理器) | [Token 结构](zh-CN-Token-结构)

本页详细记录**所有** handler 工具函数。在 README 中，这些被分为"日常"和"高级"类别——这里每个函数都有完整的参数、返回值、内部行为和边界情况说明。

此处列出的所有函数都是 `yume-dsl-rich-text` 的公开导出。

---

## 日常工具函数

这些是编写标签 handler 时最常用的函数。

---

### `parsePipeArgs(tokens, ctx?)`

```ts
function parsePipeArgs(tokens: TextToken[], ctx?: DslContext): PipeArgs
```

按管道分隔符分割 inline token，返回一个 `PipeArgs` 视图，提供文本提取、物化和尾部收集的惰性访问器。

**内部工作原理：**

1. 调用 `splitTokensByPipe(tokens, ctx)` 按 `tagDivider` 字符（默认 `|`）将 token 分割为片段。
2. 将生成的 `TextToken[][]` 包装在 `PipeArgs` 对象中，其访问器方法（`text`、`materializedTokens`、`materializedTailTokens`）在每次调用时惰性求值。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `tokens` | `TextToken[]` | 来自解析器的 inline 内容 token。这些是 `inline` handler 接收到的原始 token——文本叶节点仍包含转义序列。 |
| `ctx` | `DslContext \| undefined` | 可选的解析上下文。提供时，语法解析使用 `ctx.syntax` 而非模块默认值。从你的 handler 中转发 `ctx` 参数。 |

**返回值：** 一个 `PipeArgs` 对象。完整接口文档参见 [编写标签处理器#PipeArgs](zh-CN-编写标签处理器#PipeArgs)。

**示例：**

```ts
import { parsePipeArgs, type TagHandler } from "yume-dsl-rich-text";

const linkHandler: TagHandler = {
  inline: (tokens, ctx) => {
    const args = parsePipeArgs(tokens, ctx);
    return {
      type: "link",
      url: args.text(0),
      value: args.materializedTailTokens(1),
    };
  },
};
```

**边界情况：**

- 如果 `tokens` 为空，返回一个具有一个空片段的 `PipeArgs`：`parts` 为 `[[]]`，`has(0)` 为 `true`，`text(0)` 为 `""`。
- 如果没有管道分隔符，整个 token 数组是一个单独的片段。
- 转义的分隔符（`\|`）不被视为分割点——它们作为转义文本保留在当前片段中。

---

### `parsePipeTextArgs(text, ctx?)`

```ts
function parsePipeTextArgs(text: string, ctx?: DslContext): PipeArgs
```

与 `parsePipeArgs` 类似，但接受纯字符串而非 token。在 `raw` 和 `block` handler 中 `arg` 参数为字符串时很有用。

**内部工作原理：**

1. 通过 `createTextToken(text, ctx)` 将 `text` 包装为单个文本 token。
2. 调用 `parsePipeArgs([textToken], ctx)` 并返回结果。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `text` | `string` | 要解析的管道分隔字符串。通常是 `raw` 或 `block` handler 的 `arg` 参数。传递 `arg ?? ""` 以处理 `undefined` 的情况。 |
| `ctx` | `DslContext \| undefined` | 可选的解析上下文，用于语法和 ID 解析。 |

**返回值：** 一个 `PipeArgs` 对象，与 `parsePipeArgs` 返回的形状相同。

**示例：**

```ts
const codeHandler: TagHandler = {
  raw: (arg, content, ctx) => {
    const args = parsePipeTextArgs(arg ?? "", ctx);
    return {
      type: "code",
      lang: args.text(0, "text"),
      filename: args.text(1, ""),
      value: content,
    };
  },
};
```

**边界情况：**

- 空字符串输入：返回一个具有一个片段的 `PipeArgs`，其 `text(0)` 为 `""`。
- 字符串中的转义序列由底层 `splitTokensByPipe` 正确处理。

---

### `parsePipeTextList(text, ctx?)`

```ts
function parsePipeTextList(text: string, ctx?: DslContext): string[]
```

将管道分隔字符串分割为修剪后的字符串数组的简写。不涉及 token 树——仅返回纯字符串。

**内部工作原理：**

1. 调用 `parsePipeTextArgs(text, ctx)` 获取 `PipeArgs` 对象。
2. 将每个部分索引映射为 `parsed.text(i)`，为每个片段产生修剪后的、反转义的字符串。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `text` | `string` | 要分割的管道分隔字符串。 |
| `ctx` | `DslContext \| undefined` | 可选的解析上下文。 |

**返回值：** `string[]`——每个管道分隔片段一个修剪后的字符串。

**示例：**

```ts
import { parsePipeTextList } from "yume-dsl-rich-text";

parsePipeTextList("ts | Demo | Label");
// → ["ts", "Demo", "Label"]

parsePipeTextList("  hello  ");
// → ["hello"]

parsePipeTextList("a \\| b | c");
// → ["a | b", "c"]  — escaped pipe is not a split point
```

---

### `extractText(tokens?)`

```ts
function extractText(tokens?: TextToken[]): string
```

从 token 树中递归提取纯文本。拼接所有文本内容，不进行任何反转义或结构保留。

**内部工作原理：**

对于数组中的每个 token：
- 如果 `value` 是 `string`，追加到结果中。
- 如果 `value` 是 `TextToken[]`，递归处理子节点。

这将按文档顺序产生所有文本内容的扁平字符串。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `tokens` | `TextToken[] \| undefined` | 要提取文本的 token 树。 |

**返回值：** `string`——拼接后的纯文本。如果 `tokens` 为 `undefined`、`null` 或空数组，返回 `""`。

**示例：**

```ts
import { extractText } from "yume-dsl-rich-text";

const tokens = parseRichText("Hello $$bold(world)$$", { handlers });
extractText(tokens);
// → "Hello world"
// Note: "Hello " comes from a text token, "world" comes from
// the bold token's nested text child.
```

**重要：** `extractText` **不会**反转义。如果文本 token 包含 `"hello \\| world"`，输出会包含反斜杠：`"hello \\| world"`。要获取反转义的文本，请使用 `unescapeInline(extractText(tokens), ctx)` 或使用 `PipeArgs.text()`（后者会同时处理）。

**重要：** `extractText` **不会**保留结构。一个包裹 "hello" 的 bold token 和一个纯文本 token "hello" 贡献相同的字符串。此函数用于提取可搜索/显示文本，而非序列化。

---

### `createTextToken(value, ctx?)`

```ts
function createTextToken(value: string, ctx?: DslContext): TextToken
```

创建一个最小的文本 token，类型为 `"text"`，给定字符串值，以及自动生成的 ID。

**内部工作原理：**

调用 `createToken({ type: "text", value }, undefined, ctx)`。ID 通过标准的 `createToken` ID 解析链解析（参见下文 [#createToken](#createToken)）。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `value` | `string` | token 的文本内容。 |
| `ctx` | `DslContext \| undefined` | 可选的 ID 生成上下文。 |

**返回值：** `TextToken`——`{ type: "text", value, id }`。

**示例：**

```ts
import { createTextToken } from "yume-dsl-rich-text";

const token = createTextToken("hello");
// { type: "text", value: "hello", id: "rt-0" }
```

**用例：** 在 handler 内部手动构建 token 数组时。例如，在片段之间插入分隔符 token：

```ts
const separator = createTextToken(" | ", ctx);
```

---

## 高级工具函数

这些函数是日常工具函数的底层构建块。当你需要更低级别的控制时使用它们。

---

### `splitTokensByPipe(tokens, ctx?)`

```ts
function splitTokensByPipe(tokens: TextToken[], ctx?: DslContext): TextToken[][]
```

不带 `PipeArgs` 包装的原始管道分割函数。返回 token 数组的数组，每个片段一个。

**内部工作原理：**

遍历输入 token：

1. **非文本 token**（或值为 `TextToken[]` 的 token）原样追加到当前片段。它们永远不会被分割。

2. **文本 token**（类型为 `"text"` 且值为字符串）逐字符扫描：
   - 如果发现转义序列（通过 `readEscapedSequence`），转义形式（包括转义字符）保留在当前缓冲区中。转义内的分隔符不被视为分割点。
   - 如果在当前位置发现 `tagDivider`，已累积的缓冲区作为文本 token 刷入当前片段，开始新片段，并消耗分隔符后的空白（从下一片段开头修剪）。
   - 否则，字符追加到缓冲区。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `tokens` | `TextToken[]` | 要分割的输入 token 数组。 |
| `ctx` | `DslContext \| undefined` | 可选的语法解析上下文。 |

**返回值：** `TextToken[][]`——片段数组。即使输入为空，也至少有一个元素。

**行为细节：**

- 转义的分隔符（默认语法下的 `\|`）作为转义文本保留，不分割，不反转义。文本 `"a \\| b"` 保持为一个片段，值为 `"a \\| b"`。
- 分隔符后的空白被消耗。`"a | b"` 产生片段 `["a "]` 和 `["b"]`，而非 `["a "]` 和 `[" b"]`。
- 可以产生空片段。`"a || b"` 产生三个片段：`["a "]`、`[]`、`["b"]`。
- 具有字符串值的非文本 token（例如 raw-code token）不会被扫描分隔符。只有 `type === "text"` 的 token 才是分割候选。

**何时使用：** 仅当你需要不带 `PipeArgs` 便捷方法的原始片段时。大多数情况下，`parsePipeArgs` 是更好的选择。

---

### `materializeTextTokens(tokens, ctx?)`

```ts
function materializeTextTokens(tokens: TextToken[], ctx?: DslContext): TextToken[]
```

递归反转义文本类型叶节点中的 DSL 转义序列。这是将 `\\|` 解析为 `|`、`\\)$$` 解析为 `)$$` 等的"物化"步骤。

**关键行为：**

| Token 类型 | `value` 类型 | 操作 |
|---|---|---|
| `"text"` | `string` | 通过 `unescapeInline` 反转义——返回具有解析后值的新 token |
| `"text"` | `TextToken[]` | 递归处理子节点 |
| 其他任何类型 | `string` | **保持不变**——具有字符串值的非文本 token（例如 raw-code 内容）按原样保留 |
| 其他任何类型 | `TextToken[]` | 递归处理子节点 |

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `tokens` | `TextToken[]` | 要物化的 token 数组。 |
| `ctx` | `DslContext \| undefined` | 可选的语法解析上下文。 |

**返回值：** `TextToken[]`——文本叶节点已反转义的新数组。**不会**修改输入数组。

**示例：**

```ts
import { materializeTextTokens } from "yume-dsl-rich-text";

// Suppose tokens contain a text leaf with value "hello \\) world"
const materialized = materializeTextTokens(tokens, ctx);
// The text leaf now has value "hello ) world"
```

**为什么叫"物化"？** 在解析过程中，文本 token 保留其转义序列，以便管道分割和其他处理可以区分转义的分隔符和真实的分隔符。物化是将转义解析为其字面值的最终步骤。这是惰性完成的——仅在消费者实际需要最终文本时。

**为什么跳过非文本 token？** raw-code token 可能包含 `"console.log(\\n)"`，其中反斜杠-n 是字面 JavaScript，而非 DSL 转义。物化它会损坏内容。通过仅处理 `type === "text"` 的 token，函数避免了这个问题。

---

### `unescapeInline(str, ctx?)`

```ts
function unescapeInline(str: string, ctx?: DslContext | SyntaxConfig): string
```

反转义字符串中的所有 DSL 转义序列。执行从左到右的扫描，在每个位置调用 `readEscaped` 来消耗一个"输出单元"。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `str` | `string` | 包含要解析的 DSL 转义序列的字符串。 |
| `ctx` | `DslContext \| SyntaxConfig \| undefined` | 语法解析上下文。接受完整的 `DslContext`、裸 `SyntaxConfig` 或不传（回退到模块默认值）。 |

**返回值：** `string`——所有有效转义序列已替换为字面值的输入。

**示例：**

```ts
import { unescapeInline } from "yume-dsl-rich-text";

unescapeInline("hello \\) world");
// → "hello ) world"

unescapeInline("a \\| b \\| c");
// → "a | b | c"

unescapeInline("no escapes here");
// → "no escapes here"

// Backslash followed by non-escapable character: kept as-is
unescapeInline("path\\to\\file");
// → "path\\to\\file"  (assuming "t" and "f" are not escapable tokens)
```

**可转义 token**（默认语法下）：`)$$`、`)%`、`)*`、`%end$$`、`*end$$`、`(`、`)`、`|`、`\`。这些由 `SyntaxConfig` 派生，并按长度降序排序以实现最长匹配优先行为。

**边界情况：** 字符串末尾的单独转义字符（`\`），或后跟不可转义字符的，按字面输出。这不是错误。

---

### `readEscapedSequence(text, i, ctx?)`

```ts
function readEscapedSequence(
  text: string,
  i: number,
  ctx?: DslContext | SyntaxConfig,
): [string | null, number]
```

字符级别的转义扫描器。检查 `text` 中位置 `i` 是否是有效 DSL 转义序列的开头。

**工作原理：**

1. 检查 `text` 在位置 `i` 是否以 `escapeChar`（默认 `\`）开头。
2. 如果否：返回 `[null, i]`——不是转义，位置不变。
3. 如果是：从位置 `i + escapeChar.length` 开始检查每个 `escapableToken`（按长度降序排序以实现最长匹配优先）。
4. 如果 token 匹配：返回 `[matchedToken, positionAfterToken]`。
5. 如果存在转义字符但没有有效 token 跟随：返回 `[null, i]`——反斜杠不被消耗。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `text` | `string` | 正在扫描的完整文本。 |
| `i` | `number` | 要检查的位置。 |
| `ctx` | `DslContext \| SyntaxConfig \| undefined` | 语法解析上下文。 |

**返回值：** 一个元组：

| 返回值 | 含义 |
|---|---|
| `[escapedToken, nextIndex]` | 发现转义。`escapedToken` 是被转义的字面字符串（例如 `"\|"` 产生 `"\|"` 作为 token——管道字符）。`nextIndex` 是整个转义序列之后的位置。 |
| `[null, i]` | 此位置不是转义。索引 `i` 原样返回——调用者必须自行推进位置。 |

**示例：**

```ts
import { readEscapedSequence } from "yume-dsl-rich-text";

const text = "hello \\| world";
//            0123456789...

readEscapedSequence(text, 6);
// → ["|", 8]  — found escape for "|", next position is 8

readEscapedSequence(text, 0);
// → [null, 0]  — "h" is not an escape char
```

**`escapableTokens`** 包括（默认语法下）：`)$$`、`)%`、`)*`、`%end$$`、`*end$$`、`(`、`)`、`|`、`\`。它们按长度降序排序，因此 `%end$$` 在 `%` 之前检查，`)*` 在 `)` 之前检查，等等。

---

### `readEscaped(text, i, ctx?)`

```ts
function readEscaped(
  text: string,
  i: number,
  ctx?: DslContext | SyntaxConfig,
): [string, number]
```

在位置 `i` 读取一个"输出单元"。这是 `readEscapedSequence` 的带回退版本：

- 如果发现有效转义序列：返回反转义的字面值和其后的位置。
- 如果否：返回位置 `i` 处的单个字符和 `i + 1`。

**总是返回一个值**（不像 `readEscapedSequence` 可以返回 `null`）。这使其成为扫描循环的理想构建块。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `text` | `string` | 正在扫描的完整文本。 |
| `i` | `number` | 要读取的位置。 |
| `ctx` | `DslContext \| SyntaxConfig \| undefined` | 语法解析上下文。 |

**返回值：** `[outputString, nextIndex]`——总是有效。`outputString` 是反转义的字面值（对于转义序列）或位置 `i` 处的原始字符（对于非转义）。

**示例：**

```ts
import { readEscaped } from "yume-dsl-rich-text";

const text = "a\\|b";

readEscaped(text, 0); // → ["a", 1]
readEscaped(text, 1); // → ["|", 3]  — consumed "\|", output "|"
readEscaped(text, 3); // → ["b", 4]
```

**与 `unescapeInline` 的关系：** `unescapeInline` 本质上是一个循环，反复调用 `readEscaped` 直到字符串结束，拼接输出字符串。

---

### `createToken(draft, position?, ctx?)`

```ts
function createToken(
  draft: TokenDraft,
  position?: SourceSpan,
  ctx?: DslContext | CreateId,
): TextToken
```

通过分配 `id`（和可选的 `position`）从 `TokenDraft` 构建 `TextToken`。这是所有 token 创建最终流经的底层函数。

**ID 解析顺序：**

函数通过以下链解析 ID 生成器，使用找到的第一个：

1. 如果 `ctx` 是**函数**（即裸 `CreateId`）：直接使用。此形式用于内部上下文传递。
2. 如果 `ctx` 是具有 `createId` 属性的 **`DslContext`**：使用 `ctx.createId`。
3. 回退到**模块级别的 `activeCreateId`**（在解析运行期间由已弃用的 `withCreateId` 包装器设置）。
4. 回退到**顺序计数器**：`rt-{N}`，其中 N 从 0 递增。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `draft` | `TokenDraft` | 要最终确定的 token 形状。必须有 `type` 和 `value`。可以包含任何额外字段（它们通过 `{ ...draft, id }` 展开到结果中）。 |
| `position` | `SourceSpan \| undefined` | 可选的源码位置。提供时，作为 `result.position` 附加。仅在解析选项中设置 `trackPositions: true` 时存在。 |
| `ctx` | `DslContext \| CreateId \| undefined` | ID 解析的上下文。新代码应传递 `DslContext`。裸 `CreateId` 仅供内部使用。 |

**返回值：** `TextToken`——已分配 `id` 并附加可选 `position` 的最终 token。

**示例：**

```ts
import { createToken } from "yume-dsl-rich-text";

const token = createToken(
  { type: "bold", value: "hello" },
  undefined,
  ctx,
);
// { type: "bold", value: "hello", id: "rt-0" }  (or stable ID if ctx.createId is set)
```

**draft 上的额外字段：** 由于 `TokenDraft` 具有索引签名，你附加的任何额外字段都会展开到结果中：

```ts
const token = createToken(
  { type: "link", value: "click", href: "https://example.com" },
  undefined,
  ctx,
);
// { type: "link", value: "click", href: "https://example.com", id: "..." }
```

**新代码注意事项：** 始终传递 `DslContext` 而非裸 `CreateId` 函数。裸函数形式和模块级别的 `activeCreateId` 回退是已弃用的模式，将在未来的主版本中移除。
