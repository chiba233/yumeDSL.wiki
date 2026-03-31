# ParseOptions 选项

[处理器辅助函数](zh-CN-处理器辅助函数) | [Token 结构](zh-CN-Token-结构)

`parseRichText`、`createParser` 和 `parseStructural` 接受的配置接口。

---

## `ParserBaseOptions`（共享基类）

所有选项接口都继承此基类。

```ts
interface ParserBaseOptions {
    handlers?: Record<string, TagHandler>;
    allowForms?: readonly TagForm[];
    depthLimit?: number;
    syntax?: Partial<SyntaxInput>;
    tagName?: Partial<TagNameConfig>;
    baseOffset?: number;
    tracker?: PositionTracker;
}
```

### `handlers`

```ts
handlers?: Record<string, TagHandler>
```

标签名到 handler 定义的映射。键为标签名，值为 `TagHandler` 对象（参见 [编写标签处理器](zh-CN-编写标签处理器)）。不在 `handlers` 中的标签是未识别的，会优雅降级——它们在输出中保留为字面文本而非引发解析错误。

使用 [处理器辅助函数](zh-CN-处理器辅助函数)（`createPipeHandlers`、`createSimpleInlineHandlers` 等）来构建 handler 映射，无需重复样板代码。

### `allowForms`

```ts
type TagForm = "inline" | "raw" | "block";
allowForms?: readonly TagForm[]
```

全局限制解析器接受哪些标签形式。未列出的形式被视为 handler 不支持——解析器优雅降级（将标签语法输出为字面文本）。默认：所有形式启用（`["inline", "raw", "block"]`）。

这全局适用于**所有**标签，包括未注册的标签。如果数组中不包含 `"inline"`，即使 `$$unknown(...)$$` 也会被保留为字面文本而非被识别为标签语法。

**示例：**

```ts
// 仅 inline——适合用户生成内容中 block/raw 不安全的场景
parseRichText(input, {
    handlers,
    allowForms: ["inline"],
});

// Inline + block 但无 raw——防止 raw 内容注入
parseRichText(input, {
    handlers,
    allowForms: ["inline", "block"],
});

// 所有形式（默认行为，显式指定以提高清晰度）
parseRichText(input, {
    handlers,
    allowForms: ["inline", "raw", "block"],
});
```

### `depthLimit`

```ts
depthLimit?: number
```

递归标签解析的最大嵌套深度。默认：**50**。超过时，通过 `onError`（如果提供）报告 `DEPTH_LIMIT` 错误，问题标签降级为字面文本。

这可以防止深度嵌套或恶意输入导致的栈溢出。

### `syntax`

```ts
syntax?: Partial<SyntaxInput>
```

覆盖 DSL 语法 token。接受部分对象——只有你指定的 token 被覆盖；其余保持默认值（`$$tag(...)$$` 家族）。详见 [自定义语法](zh-CN-自定义语法)。

```ts
interface SyntaxInput {
    tagPrefix: string;    // 默认: "$$"
    tagOpen: string;      // 默认: "("
    tagClose: string;     // 默认: ")$$"
    tagDivider: string;   // 默认: "|"
    endTag: string;       // 默认: "end$$"
    rawOpen: string;      // 默认: ")%"
    blockOpen: string;    // 默认: ")*"
    blockClose: string;   // 默认: "*end$$"
    rawClose: string;     // 默认: "%end$$"
    escapeChar: string;   // 默认: "\\"
}
```

### `tagName`

```ts
tagName?: Partial<TagNameConfig>
```

覆盖标签名字符识别规则。接受部分对象。详见 [自定义标签名字符](zh-CN-自定义标签名字符)。

```ts
interface TagNameConfig {
    isTagStartChar: (char: string) => boolean;
    isTagChar: (char: string) => boolean;
}
```

- `isTagStartChar` — 判断一个字符是否可以作为标签名的开头。
- `isTagChar` — 判断一个字符是否可以出现在标签名首字符之后。

### `baseOffset`

```ts
baseOffset?: number
```

默认：**0**。当启用 `trackPositions` 时，移动所有源码位置中的 `offset` 值。在解析原始文档中非零偏移位置开始的子字符串时使用，以使位置相对于原始源码报告。

单独使用时，只移动 `offset`；`line`/`column` 保持相对于子字符串。要获得完全正确的 `line`/`column`，还需传递从原始完整文档构建的 `tracker`。

### `tracker`

```ts
tracker?: PositionTracker
```

从原始完整文档预构建的位置追踪器，通过 `buildPositionTracker(fullText)` 创建。当与 `baseOffset` 一起提供时，所有位置字段（`offset`、`line`、`column`）都相对于原始文档解析，而非被解析的子字符串。

需要 `trackPositions: true` 才能生效。

```ts
interface PositionTracker {
    resolve(offset: number): SourcePosition;
}

interface SourcePosition {
    offset: number;
    line: number;
    column: number;
}
```

---

## `ParseOptions`（继承 `ParserBaseOptions`）

由 `parseRichText` 和 `createParser` 使用。

```ts
interface ParseOptions extends ParserBaseOptions {
    createId?: CreateId;
    blockTags?: readonly BlockTagInput[];
    mode?: "render";
    onError?: (error: ParseError) => void;
    trackPositions?: boolean;
}
```

### `createId`

```ts
type CreateId = (token: TokenDraft) => string;
createId?: CreateId
```

覆盖 token ID 生成。接收 `TokenDraft`（`id` 赋值前）并须返回唯一字符串。

默认：解析本地顺序计数器，产生 `rt-0`、`rt-1`、`rt-2`、... ID 在单次解析调用中是确定性的，但当 token 增加、删除或重排时会改变。

要获得在周围编辑中保持稳定的基于内容的 ID，请使用 `createEasyStableId()`。参见 [稳定 Token ID](zh-CN-稳定-Token-ID)。

```ts
import { createEasyStableId, parseRichText } from "yume-dsl-rich-text";

const tokens = parseRichText(input, {
    handlers,
    createId: createEasyStableId(),
});
```

### `blockTags`

```ts
type MultilineForm = "raw" | "block";
type BlockTagInput = string | { tag: string; forms?: readonly MultilineForm[] };
blockTags?: readonly BlockTagInput[]
```

接受 block 级换行规范化的标签。接受纯字符串（两种形式都规范化）或 `{ tag, forms }` 对象（仅特定形式）。使用 `declareMultilineTags()` 构建。

**自动派生：** 如果省略 `blockTags`，解析器从 `handlers` 自动派生列表——每个 handler 具有 `raw` 或 `block` 方法的标签都会被包含。仅在需要覆盖默认值时才显式提供 `blockTags`。

详见 [处理器辅助函数](zh-CN-处理器辅助函数) 中 `declareMultilineTags` 的说明。

### `mode`

```ts
mode?: "render"
```

**已弃用。** 唯一接受的值为 `"render"`。此字段为向后兼容而存在；在新代码中请省略。语法高亮用例请直接使用 `parseStructural`。参见 [待弃用 API](zh-CN-待弃用-API)。

### `onError`

```ts
(error: ParseError) => void
onError?: (error: ParseError) => void
```

解析过程中遇到的每个解析错误都会调用此回调。如果省略，错误会被**静默丢弃**——解析器优雅降级并继续。

```ts
interface ParseError {
    code: ErrorCode;
    message: string;
    line: number;
    column: number;
    snippet: string;
}

type ErrorCode =
    | "DEPTH_LIMIT"
    | "UNEXPECTED_CLOSE"
    | "INLINE_NOT_CLOSED"
    | "BLOCK_NOT_CLOSED"
    | "BLOCK_CLOSE_MALFORMED"
    | "RAW_NOT_CLOSED"
    | "RAW_CLOSE_MALFORMED";
```

详见 [错误处理](zh-CN-错误处理)。

**示例：**

```ts
const errors: ParseError[] = [];
const tokens = parseRichText(input, {
    handlers,
    onError: (err) => errors.push(err),
});
// tokens 包含尽力输出；errors 包含所有问题
```

### `trackPositions`

```ts
trackPositions?: boolean
```

默认：**false**。当为 `true` 时，输出中的每个 `TextToken` 都会收到一个 `position` 属性，包含描述其在源文本中起止位置的 `SourceSpan`。

```ts
interface SourceSpan {
    start: SourcePosition;
    end: SourcePosition;
}

interface SourcePosition {
    offset: number;
    line: number;
    column: number;
}
```

详见 [源码位置追踪](zh-CN-源码位置追踪)。

---

## `StructuralParseOptions`（继承 `ParserBaseOptions`）

由 `parseStructural` 使用。在 `ParserBaseOptions` 基础上扩展了最少的新增字段。

```ts
interface StructuralParseOptions extends ParserBaseOptions {
    trackPositions?: boolean;
}
```

### `trackPositions`

```ts
trackPositions?: boolean
```

默认：**false**。当为 `true` 时，每个 `StructuralNode` 都会收到一个 `position` 属性，包含源码位置数据。

所有其他字段继承自 `ParserBaseOptions`（见上方）。

`StructuralParseOptions` **不**包含 `createId`、`blockTags`、`onError` 或 `mode`。结构化解析器产生 `StructuralNode` 树（而非 `TextToken` 数组），不分配 ID，不执行换行规范化，且无需 handler 注册即可接受所有语法上有效的标签。
