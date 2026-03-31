# Token 结构

[ParseOptions 选项](zh-CN-ParseOptions-选项) | [稳定 Token ID](zh-CN-稳定-Token-ID)

yume-dsl-rich-text AST 中的每个解析节点都是一个 `TextToken`。Handler 产生 `TokenDraft` 对象，解析器分配 ID 和位置后产生最终的 `TextToken` 数组。

---

## `TextToken`

```ts
interface TextToken {
    type: string;
    value: string | TextToken[];
    id: string;
    position?: SourceSpan;
    [key: string]: unknown;
}
```

### `type`

标识 token 类型的字符串。

- 纯文本节点：`"text"`。
- 标签节点：handlers 中注册的标签名（例如 `"bold"`、`"link"`、`"code"`）。
- Handler 生成的 token：handler 的 `TokenDraft` 返回的任意 `type` 字符串。

### `value`

Token 的内容。形状取决于标签形式：

- **文本节点**（`type: "text"`）：`string` — 字面文本内容。
- **Inline 形式标签**：`TextToken[]` — 递归解析的子 token。Handler 接收 inline 子 token 并通常返回它们（可能通过 `materializeTextTokens` 物化）。
- **Block 形式标签**：`TextToken[]` — 递归解析的 block 正文内容。
- **Raw 形式标签**：`string` — 原始内容字符串，不解析嵌套标签。

注意 `value` 的类型为 `string | TextToken[]`。使用 `typeof token.value === "string"` 来进行判别。

### `id`

每次解析唯一的标识符字符串。默认：顺序生成 `rt-0`、`rt-1`、`rt-2`、...，由解析本地计数器生成。通过 `ParseOptions.createId` 覆盖。使用 `createEasyStableId()` 获取基于内容的稳定 ID，参见 [稳定 Token ID](zh-CN-稳定-Token-ID)。

### `position`

仅在 [ParseOptions 选项](zh-CN-ParseOptions-选项) 中设置 `trackPositions: true` 时存在。包含带有起止位置的 `SourceSpan`。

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

### 索引签名

```ts
[key: string]: unknown
```

Handler 返回的额外字段会保留在 token 上。例如，link handler 可能附加 `url: string`，code handler 可能附加 `lang: string`。

使用 `typeof` 缩窄来访问这些字段：

```ts
if (typeof token.url === "string") {
    console.log(token.url);
}
```

要获得完整的类型安全，请使用下方描述的强类型模式。

---

## `TokenDraft`

```ts
interface TokenDraft {
    type: string;
    value: string | TextToken[];
    [key: string]: unknown;
}
```

Handler 返回的内容。与 `TextToken` 结构相同，但**没有** `id` 和 `position`——解析器在 handler 返回后自动添加这些。

Handler 必须至少设置 `type` 和 `value`。任何附加字段（例如 `url`、`lang`、`title`）会原封不动地传递到最终的 `TextToken`。

```ts
// 在 handler 内部:
return {
    type: "link",
    value: childTokens,      // 必填
    url: "https://example.com", // 额外字段——保留在 TextToken 上
};
```

---

## 强类型

`TextToken` 上的索引签名使基础接口对任何 handler 保持灵活，但你可以——也应该——为你自己的标签类型扩展它，以在消费层获得完整的类型安全。

### 模式：判别联合

为每个标签定义类型化的 token 接口，创建联合类型，在解析调用处进行一次类型转换，然后用 `switch` 基于 `type` 进行穷举缩窄。

```ts
import { parseRichText, type TextToken } from "yume-dsl-rich-text";

// 1. 定义领域特定的 token 接口

interface PlainText extends TextToken {
    type: "text";
    value: string;
}

interface BoldToken extends TextToken {
    type: "bold";
    value: TextToken[];
}

interface LinkToken extends TextToken {
    type: "link";
    url: string;
    value: TextToken[];
}

interface CodeBlockToken extends TextToken {
    type: "code";
    lang: string;
    value: string;
}

// 2. 创建判别联合

type MyToken = PlainText | BoldToken | LinkToken | CodeBlockToken;

// 3. 在解析边界处进行一次类型转换

const tokens = parseRichText(input, { handlers }) as MyToken[];

// 4. 在渲染函数中完整类型缩窄

function render(token: MyToken): string {
    switch (token.type) {
        case "text":
            return token.value; // string——从 PlainText 缩窄
        case "bold":
            return `<b>${token.value.map((t) => render(t as MyToken)).join("")}</b>`;
        case "link":
            return `<a href="${token.url}">${token.value.map((t) => render(t as MyToken)).join("")}</a>`;
            // token.url 为 string——从 LinkToken 缩窄
        case "code":
            return `<pre data-lang="${token.lang}">${token.value}</pre>`;
            // token.lang 为 string——从 CodeBlockToken 缩窄
            // token.value 为 string——从 CodeBlockToken 缩窄
        default: {
            const _exhaustive: never = token;
            return String(_exhaustive);
        }
    }
}
```

### 简单场景：`typeof` 缩窄

在不定义完整接口的情况下快速访问 handler 附加的字段，可使用运行时 `typeof` 检查：

```ts
for (const token of tokens) {
    if (token.type === "link" && typeof token.url === "string") {
        console.log("Link to:", token.url);
    }
    if (token.type === "code" && typeof token.lang === "string") {
        console.log("Language:", token.lang);
    }
}
```

这比判别联合方式安全性较低（无穷举检查，无编译时字段存在保证），但适合临时访问。
