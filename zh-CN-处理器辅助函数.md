# 处理器辅助函数

[自定义标签名字符](zh-CN-自定义标签名字符) | [ParseOptions 选项](zh-CN-ParseOptions-选项)

处理器辅助函数让你可以批量注册标签，无需编写重复的 handler 对象。

---

## `createPipeHandlers(definitions)`

```ts
function createPipeHandlers<const T extends Record<string, PipeHandlerDefinition>>(
    definitions: T
): { [K in keyof T]: TagHandler }
```

推荐的 handler 辅助函数，适用于需要管道参数、多种形式或自定义逻辑的标签。每个 handler 回调接收预解析的 `PipeArgs`，因此你永远不需要自己调用 `parsePipeArgs`。

### `PipeHandlerDefinition` 接口

```ts
interface PipeHandlerDefinition {
    inline?: (args: PipeArgs, ctx?: DslContext) => TokenDraft;
    raw?: (args: PipeArgs, content: string, ctx?: DslContext, rawArg?: string) => TokenDraft;
    block?: (args: PipeArgs, content: TextToken[], ctx?: DslContext, rawArg?: string) => TokenDraft;
}
```

每种形式的回调签名工作方式如下：

#### `inline` 回调

```ts
(args: PipeArgs, ctx?: DslContext) => TokenDraft
```

- **`args`** — 通过 `parsePipeArgs(tokens, ctx)` 从 inline 子 token 预解析的 `PipeArgs` 对象。解析器按管道分隔符拆分 inline 内容，并在结果上提供访问器方法（`text()`、`materializedTokens()` 等）。参见下方的 `PipeArgs`。
- **`ctx`** — 可选的 `DslContext`，提供活动的语法配置和 `createId` 工厂。
- **无 `rawArg`** — inline 形式没有单独的参数字符串。所有内容都在 inline 子 token 中。

#### `raw` 回调

```ts
(args: PipeArgs, content: string, ctx?: DslContext, rawArg?: string) => TokenDraft
```

- **`args`** — 通过 `parsePipeTextArgs(arg ?? "", ctx)` 从参数字符串（标签前缀和 raw-open 定界符之间的文本）预解析的 `PipeArgs` 对象。它将纯参数字符串包装为文本 token 并按管道拆分。
- **`content`** — raw-open 和 raw-close 定界符之间的 raw 正文字符串。不进行递归解析；完全按原样保留（多行标签经过换行规范化后）。
- **`ctx`** — 可选的 `DslContext`。
- **`rawArg`** — 管道解析前的原始参数字符串。在需要未解析参数时有用（例如将其传递到输出 token）。

#### `block` 回调

```ts
(args: PipeArgs, content: TextToken[], ctx?: DslContext, rawArg?: string) => TokenDraft
```

- **`args`** — 通过 `parsePipeTextArgs(arg ?? "", ctx)` 从参数字符串预解析的 `PipeArgs` 对象，与 raw 形式相同。
- **`content`** — 通过递归解析 block 正文产生的 `TextToken[]` 数组。block 内所有嵌套标签均已完全解析。
- **`ctx`** — 可选的 `DslContext`。
- **`rawArg`** — 管道解析前的原始参数字符串。

### `PipeArgs` 接口

```ts
interface PipeArgs {
    parts: TextToken[][];
    has: (index: number) => boolean;
    text: (index: number, fallback?: string) => string;
    materializedTokens: (index: number, fallback?: TextToken[]) => TextToken[];
    materializedTailTokens: (startIndex: number, fallback?: TextToken[]) => TextToken[];
}
```

| 方法 | 返回值 | 描述 |
|---|---|---|
| `parts` | `TextToken[][]` | 按管道分隔符拆分的原始 token 段。 |
| `has(i)` | `boolean` | 如果段 `i` 存在则为 `true`。 |
| `text(i, fallback?)` | `string` | 段 `i` 提取为纯文本，已取消转义并修剪空白。如果缺失则返回 `fallback`（默认 `""`）。 |
| `materializedTokens(i, fallback?)` | `TextToken[]` | 段 `i` 的文本叶子已取消转义但保留 token 结构。如果缺失则返回 `fallback`（默认 `[]`）。 |
| `materializedTailTokens(start, fallback?)` | `TextToken[]` | 从 `start` 开始的所有段展平为单个数组，然后物化。适用于可能本身包含管道的"标签"内容。 |

### 完整示例

```ts
import {
    createPipeHandlers,
    type PipeArgs,
    type TextToken,
    type TokenDraft,
} from "yume-dsl-rich-text";

const handlers = createPipeHandlers({
    // 仅 inline: $$link(https://example.com | click here)$$
    link: {
        inline(args: PipeArgs): TokenDraft {
            return {
                type: "link",
                url: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
    },

    // Inline + block: $$info(tip)$$ 或 $$info(tip)*\ncontent\n*end$$
    info: {
        inline(args: PipeArgs): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
        block(args: PipeArgs, content: TextToken[]): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: content,
            };
        },
    },

    // 仅 raw: $$code(ts)%\nconst x = 1;\n%end$$
    code: {
        raw(args: PipeArgs, content: string): TokenDraft {
            return {
                type: "code",
                lang: args.text(0, "text"),
                value: content,
            };
        },
    },
});
```

### 何时使用哪个辅助函数

| 辅助函数 | 管道感知? | Inline | Raw | Block | 最佳适用场景 |
|---|---|---|---|---|---|
| **`createPipeHandlers`** | 是 | 是 | 是 | 是 | 大多数标签——一个定义覆盖任意形式组合 |
| `createSimpleInlineHandlers` | 否 | 是 | — | — | 批量注册简单的 inline 包装器 |
| `createSimpleBlockHandlers` | 否 | — | — | 是 | 批量注册简单的 block 包装器 |
| `createSimpleRawHandlers` | 否 | — | 是 | — | 批量注册简单的 raw 包装器 |
| `declareMultilineTags` | — | — | — | — | 仅声明换行规范化（不创建 handler） |

---

## `createSimpleInlineHandlers(names)`

```ts
function createSimpleInlineHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

创建仅 inline 的 handler。每个 handler 通过 `materializeTextTokens`（递归取消 DSL 转义序列在文本类型叶子 token 中的转义）物化子 token，并将其包装为类型化 token。

**输出 token 形状：**

```ts
{ type: tagName, value: materializedTokens }
```

其中 `materializedTokens` 是所有文本叶子已取消转义的 `TextToken[]`。

`const` 泛型保留了字面键类型，因此返回的记录具有精确的字符串字面键（例如 `Record<"bold" | "italic", TagHandler>`）而非 `Record<string, TagHandler>`。

```ts
import { createSimpleInlineHandlers } from "yume-dsl-rich-text";

const handlers = createSimpleInlineHandlers(["bold", "italic", "underline"]);
// 类型: Record<"bold" | "italic" | "underline", TagHandler>

// 等价于:
// {
//   bold:      { inline: (tokens, ctx) => ({ type: "bold", value: materializeTextTokens(tokens, ctx) }) },
//   italic:    { inline: (tokens, ctx) => ({ type: "italic", value: materializeTextTokens(tokens, ctx) }) },
//   underline: { inline: (tokens, ctx) => ({ type: "underline", value: materializeTextTokens(tokens, ctx) }) },
// }
```

---

## `createSimpleBlockHandlers(names)`

```ts
function createSimpleBlockHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

创建仅 block 的 handler。每个 handler 直接传递参数和递归解析的内容。

**输出 token 形状：**

```ts
{ type: tagName, arg, value: content }
```

- `arg` 为 `string | undefined`——标签名和 block-open 定界符之间的文本。未提供参数时为 `undefined`。
- `content` 为 `TextToken[]`——递归解析的 block 正文。

```ts
import { createSimpleBlockHandlers } from "yume-dsl-rich-text";

const handlers = createSimpleBlockHandlers(["info", "warning", "collapse"]);
// 类型: Record<"info" | "warning" | "collapse", TagHandler>
```

---

## `createSimpleRawHandlers(names)`

```ts
function createSimpleRawHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

创建仅 raw 的 handler。与 `createSimpleBlockHandlers` 类似但内容为 `string`（不进行递归解析）。

**输出 token 形状：**

```ts
{ type: tagName, arg, value: content }
```

- `arg` 为 `string | undefined`。
- `content` 为 `string`——raw-open 和 raw-close 定界符之间的原始文本，不解析嵌套标签。

```ts
import { createSimpleRawHandlers } from "yume-dsl-rich-text";

const handlers = createSimpleRawHandlers(["code", "math", "latex"]);
// 类型: Record<"code" | "math" | "latex", TagHandler>
```

---

## `declareMultilineTags(names)`

```ts
type MultilineForm = "raw" | "block";
type BlockTagInput = string | { tag: string; forms?: readonly MultilineForm[] };

function declareMultilineTags<const T extends readonly BlockTagInput[]>(
    names: T
): BlockTagInput[]
```

**不**创建 handler。仅声明哪些标签需要换行规范化。返回一个 `BlockTagInput[]` 数组，传递给 `ParseOptions.blockTags`。

### 规范化的作用

对于列在 `blockTags` 中的标签，解析器会剥离：

- raw-open `)%` 或 block-open `)*` 定界符之后紧跟的 `\n`（或 `\r\n`）
- `*end$$` 或 `%end$$` 闭合标记之前紧邻的 `\n`（或 `\r\n`）

这允许多行标签内容从开启器下一行开始、在闭合标记上一行结束，而不会在输出中注入额外的空行。

### 输入形式

- **纯字符串** — 规范化同时应用于 raw 和 block 形式（向后兼容）。
- **对象 `{ tag, forms }`** — 规范化仅限于指定的形式。

### 自动派生

如果 `ParseOptions` 中省略了 `blockTags`，解析器会从 handlers 自动派生列表：每个 handler 具有 `raw` 或 `block` 方法的标签都被视为需要规范化的 block 标签。仅在需要覆盖默认值时才显式提供 `blockTags`。

### 示例

**基础——所有多行形式规范化：**

```ts
import { declareMultilineTags, createParser } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers,
    blockTags: declareMultilineTags(["info", "warning", "collapse"]),
});
```

**精细——code 仅在 raw 形式中规范化：**

```ts
import { declareMultilineTags, createParser } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers,
    blockTags: declareMultilineTags([
        "info",                              // raw 和 block 形式都规范化
        "warning",                           // raw 和 block 形式都规范化
        { tag: "code", forms: ["raw"] },     // 仅 raw 形式
    ]),
});
```

---

## 已弃用的辅助函数

以下辅助函数已弃用，将在未来版本中移除：

| 已弃用的辅助函数 | 替代方案 |
|---|---|
| `createPipeBlockHandlers` | 使用带 `block` 方法的 `createPipeHandlers` |
| `createPipeRawHandlers` | 使用带 `raw` 方法的 `createPipeHandlers` |
| `createPassthroughTags` | 使用 `createSimpleInlineHandlers` |
