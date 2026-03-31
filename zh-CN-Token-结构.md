# Token 结构

[ParseOptions 选项](zh-CN-ParseOptions-选项) | [稳定 Token ID](zh-CN-稳定-Token-ID)

解析器把 DSL 文本变成一棵 token 树。树上每个节点就是一个 `TextToken`。
你的 handler 返回 `TokenDraft`（半成品），解析器自动补上 `id` 和 `position` 变成最终的 `TextToken`。

---

## 一张图看懂

```
你的 DSL 文本
    │
    ▼
解析器扫描
    │
    ├─ 纯文本 → TextToken { type: "text", value: "Hello ", id: "rt-0" }
    │
    └─ $$bold(world)$$ → 调用你的 handler
                              │
                              ▼
                         handler 返回 TokenDraft
                         { type: "bold", value: [...子token] }
                              │
                              ▼
                         解析器补上 id + position
                              │
                              ▼
                         TextToken { type: "bold", value: [...], id: "rt-1" }
```

---

## `TextToken`

```ts
interface TextToken {
    type: string;                // "text" 或 handler 返回的类型
    value: string | TextToken[]; // 文本内容 或 子 token 数组
    id: string;                  // 解析内唯一标识
    position?: SourceSpan;       // 源码坐标（开了 trackPositions 才有）
    [key: string]: unknown;      // handler 附加的额外字段
}
```

### 各字段说明

| 字段         | 什么意思                                                                                  |
|------------|---------------------------------------------------------------------------------------|
| `type`     | 纯文本是 `"text"`，标签节点是 handler 返回的 `type`（通常是标签名如 `"bold"`，但也可以是自定义类型如 `"version-note"`） |
| `value`    | 文本节点 → `string`；inline/block 标签 → `TextToken[]`（子节点）；raw 标签 → `string`（原始内容）          |
| `id`       | 默认顺序编号 `rt-0, rt-1, ...`。想要稳定 ID → [稳定 Token ID](zh-CN-稳定-Token-ID)                   |
| `position` | `trackPositions: true` 时才有。详见 [源码位置追踪](zh-CN-源码位置追踪)                                  |
| `[key]`    | handler 返回什么额外字段就保留什么。比如 link 的 `url`、code 的 `lang`                                   |

**判断 value 类型：** `typeof token.value === "string"` → 文本/raw；否则 → 子 token 数组。

---

## `TokenDraft`

```ts
interface TokenDraft {
    type: string;
    value: string | TextToken[];

    [key: string]: unknown;
}
```

handler 返回的东西。和 `TextToken` 一样，但**没有 `id` 和 `position`**——解析器会自动补。

handler 必须设 `type` 和 `value`，想加什么额外字段随便加：

```ts
return {
    type: "link",
    value: childTokens,               // 必须
    url: "https://example.com",       // 额外字段，会原样保留在 TextToken 上
};
```

---

## 强类型

基础 `TextToken` 用索引签名保持灵活，但你可以——也应该——给自己的标签定义精确类型。

### 推荐方式：判别联合

```ts
// 1. 给每个标签定义接口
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

// 2. 联合类型
type MyToken = PlainText | BoldToken | LinkToken | CodeBlockToken;

// 3. 解析时 cast 一次
const tokens = parseRichText(input, {handlers}) as MyToken[];

// 4. switch 穷举
function render(token: MyToken): string {
    switch (token.type) {
        case "text":
            return token.value;
        case "bold":
            return `<b>${token.value.map(t => render(t as MyToken)).join("")}</b>`;
        case "link":
            return `<a href="${token.url}">${token.value.map(t => render(t as MyToken)).join("")}</a>`;
        case "code":
            return `<pre data-lang="${token.lang}">${token.value}</pre>`;
        default: {
            const _: never = token;
            return String(_);
        }
    }
}
```

### 简单场景：typeof 缩窄

不想定义接口的话，运行时 `typeof` 也行：

```ts
if (token.type === "link" && typeof token.url === "string") {
    console.log("Link to:", token.url);
}
```

安全性不如判别联合（没有穷举检查），但临时用用够了。
