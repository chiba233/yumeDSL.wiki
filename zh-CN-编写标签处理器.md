# 编写标签处理器

[稳定 Token ID](zh-CN-稳定-Token-ID) | [处理器工具函数](zh-CN-处理器工具函数)

大多数标签应使用 [处理器辅助函数](zh-CN-处理器辅助函数)（`createSimpleInlineHandlers`、`createPipeHandlers` 等）。只有当辅助函数无法表达你的逻辑时——例如需要条件输出、验证、副作用，或者需要在管道感知的 handler 中访问原始 arg 字符串时——才需要手写 `TagHandler`。

---

## `TagHandler` 接口

```ts
interface TagHandler {
  inline?: (tokens: TextToken[], ctx?: DslContext) => TokenDraft;
  raw?: (arg: string | undefined, content: string, ctx?: DslContext) => TokenDraft;
  block?: (arg: string | undefined, content: TextToken[], ctx?: DslContext) => TokenDraft;
}
```

`TagHandler` 是一个普通对象，最多包含三个可选方法，分别对应三种 DSL 形式。你只需实现你的标签所支持的形式。解析器根据用户编写的语法形式调用相应的方法。

---

### `inline` Handler

```ts
inline?: (tokens: TextToken[], ctx?: DslContext) => TokenDraft;
```

当用户编写 inline 形式时调用：`$$tagName(inline content)$$`。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `tokens` | `TextToken[]` | 从括号内递归解析的子 token。文本叶节点的 `value` 字符串中仍包含转义序列——它们尚未被反转义。非文本子 token（来自嵌套标签）已完全形成。 |
| `ctx` | `DslContext \| undefined` | 包含 `syntax`（活跃的 `SyntaxConfig`）和可选的 `createId`（ID 生成器）的解析上下文。将此传递给任何工具函数调用（`parsePipeArgs`、`createToken` 等），以确保一致的语法和 ID 生成。 |

**返回值：** `TokenDraft`——至少包含 `type` 和 `value` 的对象，以及你的 token 需要的任何额外字段。解析器会在将其添加到输出树之前分配 `id` 和可选的 `position`。

**转义序列说明：** `tokens` 数组中的文本叶节点包含原始转义序列。例如，如果用户编写了 `$$bold(hello \| world)$$`，文本 token 的值将是 `"hello \\| world"`，而不是 `"hello | world"`。如果你需要反转义的文本，请使用 `materializeTextTokens(tokens, ctx)` 或 `extractText(tokens)` + `unescapeInline(text, ctx)`。如果你使用 `parsePipeArgs`，其 `.text()` 和 `.materializedTokens()` 方法会为你处理反转义。

---

### `raw` Handler

```ts
raw?: (arg: string | undefined, content: string, ctx?: DslContext) => TokenDraft;
```

当用户编写 raw 形式时调用：

```
$$tagName(arg)%
raw content here
%end$$
```

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `arg` | `string \| undefined` | `(` 和 `)%` 之间的文本。当用户编写空参数（仅 `$$tagName()%`）时为 `undefined`。注意：这不是管道解析后的结果——它是原始 arg 字符串。如果需要管道分割，请使用 `parsePipeTextArgs(arg ?? "", ctx)`。 |
| `content` | `string` | 开头 `)%\n` 和结尾 `\n%end$$` 之间的原始字符串。这**未经解析**——它是用户编写的原文，包括任何 DSL 语法字符、换行符和缩进。这是 raw handler 的关键特征：内容是不透明的。 |
| `ctx` | `DslContext \| undefined` | 解析上下文。传递给工具函数调用。 |

**返回值：** `TokenDraft`。

**raw handler 的用例：** 代码块、数学表达式、嵌入的 JSON/YAML、图表定义——任何不应被递归解析为 DSL 标记的内容。

---

### `block` Handler

```ts
block?: (arg: string | undefined, content: TextToken[], ctx?: DslContext) => TokenDraft;
```

当用户编写 block 形式时调用：

```
$$tagName(arg)*
block content here with $$nested(tags)$$ supported
*end$$
```

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `arg` | `string \| undefined` | `(` 和 `)*` 之间的文本。当用户编写空参数时为 `undefined`。与 `raw` 一样，这是原始 arg 字符串；使用 `parsePipeTextArgs` 进行管道分割。 |
| `content` | `TextToken[]` | 从 block 主体递归解析的 token。与 `raw` 不同，此内容已被解析——block 主体内的嵌套标签、转义和所有 DSL 语法都已处理。文本叶节点仍包含转义序列（与 `inline` 相同）。 |
| `ctx` | `DslContext \| undefined` | 解析上下文。 |

**返回值：** `TokenDraft`。

---

### 不支持的形式

你只需实现标签支持的形式。如果用户编写了 handler 未实现的形式，解析器会优雅降级：整个标记（包括 `$$tagName(...)$$` 分隔符）作为纯文本输出。不会抛出错误。

例如，如果你的 handler 只实现了 `inline`，而用户编写了 raw 形式，raw 语法会被视为纯文本：

```ts
const handlers = {
  bold: {
    inline: (tokens, ctx) => ({ type: "bold", value: materializeTextTokens(tokens, ctx) }),
    // No raw or block -- those forms degrade to plain text
  },
};
```

你也可以在 `ParseOptions` 中使用 `allowForms` 来全局限制解析器接受的形式。

---

## 完整示例：辅助函数 + 手动 Handler

此示例展示了常见模式：大多数标签使用辅助函数，而具有自定义逻辑的标签使用手动 handler：

```ts
import {
  createSimpleInlineHandlers,
  createPipeHandlers,
  parseRichText,
  parsePipeTextArgs,
  materializeTextTokens,
  type TextToken,
  type DslContext,
  type TagHandler,
  type TokenDraft,
} from "yume-dsl-rich-text";

// --- Simple inline wrappers via helper ---
const simple = createSimpleInlineHandlers(["bold", "italic", "underline"]);

// --- Pipe-aware handlers via helper ---
const piped = createPipeHandlers({
  link: {
    inline: (args, ctx) => ({
      type: "link",
      url: args.text(0),
      value: args.materializedTailTokens(1),
    }),
  },
  img: {
    inline: (args) => ({
      type: "image",
      src: args.text(0),
      alt: args.text(1, ""),
      value: "",
    }),
  },
});

// --- Manual handler: code tag with raw form, validation, and pipe arg ---
const manual: Record<string, TagHandler> = {
  code: {
    raw: (arg: string | undefined, content: string, ctx?: DslContext): TokenDraft => {
      // Parse the arg for language hint
      const pipeArgs = parsePipeTextArgs(arg ?? "", ctx);
      const lang = pipeArgs.text(0, "text");
      const label = pipeArgs.text(1, "");

      // Validate: code block must not be empty
      const trimmed = content.trim();
      if (!trimmed) {
        // Returning an empty code token is valid; the consumer decides how to handle it.
        // Alternatively, you could report an error via ctx if you had an onError channel.
      }

      return {
        type: "code",
        lang,
        label,
        value: trimmed,
      };
    },
  },
};

// --- Combine all handlers ---
const handlers = { ...simple, ...piped, ...manual };

const tokens = parseRichText(
  "$$bold(Hello)$$ $$link(https://example.com | click here)$$",
  { handlers },
);
```

---

## `PipeArgs`

`PipeArgs` 是 `parsePipeArgs` 和 `parsePipeTextArgs` 返回的结构化视图。它提供对管道分隔片段的惰性访问器。参见 [处理器工具函数#parsePipeArgs](zh-CN-处理器工具函数#parsePipeArgs) 了解如何获取。

```ts
interface PipeArgs {
  parts: TextToken[][];
  has: (index: number) => boolean;
  text: (index: number, fallback?: string) => string;
  materializedTokens: (index: number, fallback?: TextToken[]) => TextToken[];
  materializedTailTokens: (startIndex: number, fallback?: TextToken[]) => TextToken[];
}
```

---

### `parts`

```ts
parts: TextToken[][]
```

按管道分隔符分割后的原始 token 数组。每个元素是一个片段的 token。文本叶节点中的转义序列**尚未**被解析——这是未处理的分割结果。

通常你不会直接访问 `parts`。请使用下面的访问器方法。`parts` 暴露出来是为了高级用例，当你需要原始 token 结构时（例如计算片段数、使用自定义逻辑迭代）。

---

### `has(index)`

```ts
has: (index: number) => boolean
```

如果给定索引处存在片段，返回 `true`。对于负索引和超出 parts 数组末尾的索引返回 `false`。

```ts
const args = parsePipeArgs(tokens, ctx);
if (args.has(1)) {
  // A second segment was provided
}
```

---

### `text(index, fallback?)`

```ts
text: (index: number, fallback?: string) => string
```

返回 `index` 处片段的纯文本内容：
1. 从片段的 token 中提取文本（递归，通过 `extractText`）
2. 反转义 DSL 转义序列（通过 `unescapeInline`）
3. 去除首尾空白

如果片段不存在，返回 `fallback`（默认值：`""`）。

```ts
const args = parsePipeArgs(tokens, ctx);
const url = args.text(0);           // First segment as plain string
const title = args.text(1, "");     // Second segment, empty string if missing
const lang = args.text(2, "text");  // Third segment, "text" if missing
```

**注意：** 这会丢弃所有 token 结构。如果片段包含嵌套标签（例如 `$$bold(label)$$ text`），你得到的是不含任何标记的扁平纯文本。当你需要保留结构时，请使用 `materializedTokens`。

---

### `materializedTokens(index, fallback?)`

```ts
materializedTokens: (index: number, fallback?: TextToken[]) => TextToken[]
```

返回 `index` 处片段的 token，其中文本类型叶节点的转义序列已解析。非文本 token（来自嵌套标签）保持不变。当片段包含你想要渲染的富文本内容时，请使用此方法。

如果片段不存在，返回 `fallback`（默认值：`[]`）。

```ts
const args = parsePipeArgs(tokens, ctx);
return {
  type: "link",
  url: args.text(0),                      // URL as plain string
  value: args.materializedTokens(1, []),   // Display text as token tree
};
```

内部调用 `materializeTextTokens(parts[index], ctx)`。

---

### `materializedTailTokens(startIndex, fallback?)`

```ts
materializedTailTokens: (startIndex: number, fallback?: TextToken[]) => TextToken[]
```

取 `startIndex` 及之后的所有片段，将它们展平为单个 token 数组，然后进行物化（反转义文本叶节点）。这适用于第一个参数是固定格式值（如 URL），其后所有内容都是可能包含管道的自由格式显示文本的模式：

```ts
// Input: $$link(https://example.com | Click | here | for details)$$
const args = parsePipeArgs(tokens, ctx);
return {
  type: "link",
  url: args.text(0),                         // "https://example.com"
  value: args.materializedTailTokens(1, []),  // All of "Click | here | for details" as tokens
};
```

如果 `startIndex` 为负数或超出 parts 数组范围，返回 `fallback`（默认值：`[]`）。

**为什么要展平？** 没有 `materializedTailTokens`，你需要手动迭代 `parts.slice(startIndex)`、展平并物化。此方法封装了这一模式。

---

## `parsePipeTextList`

```ts
function parsePipeTextList(text: string, ctx?: DslContext): string[]
```

一个便捷函数，将纯文本管道分隔字符串分割为修剪后的字符串数组。不涉及 token 树——纯粹是字符串级别的操作。

**参数：**

| 参数 | 类型 | 说明 |
|---|---|---|
| `text` | `string` | 要分割的管道分隔字符串。 |
| `ctx` | `DslContext \| undefined` | 可选的语法解析上下文（决定管道字符）。 |

**返回值：** `string[]`——每个管道分隔片段一个条目，已修剪。

**示例：**

```ts
import { parsePipeTextList } from "yume-dsl-rich-text";

parsePipeTextList("ts | Demo | Label");
// → ["ts", "Demo", "Label"]

parsePipeTextList("single");
// → ["single"]

parsePipeTextList("");
// → [""]
```

**内部实现：** 将 `text` 包装在文本 token 中，调用 `parsePipeTextArgs`，然后将每部分映射为其 `.text()` 表示。这意味着转义序列被正确处理——`"a \\| b"` 产生 `["a | b"]`，而不是 `["a ", " b"]`。

**在手动 handler 中的使用：** 这是 raw 和 block handler 中 `arg` 参数为字符串且需要按管道分割时的首选：

```ts
const handlers = {
  code: {
    raw: (arg, content, ctx) => {
      const parts = parsePipeTextList(arg ?? "", ctx);
      const lang = parts[0] || "text";
      const filename = parts[1] || "";
      return { type: "code", lang, filename, value: content };
    },
  },
};
```
