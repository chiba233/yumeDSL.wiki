# 处理器辅助函数

[自定义标签名字符](zh-CN-自定义标签名字符) | [ParseOptions 选项](zh-CN-ParseOptions-选项)

你定义了一堆标签（bold、link、code……），每个都要写 handler 对象？太累了。
辅助函数帮你**批量注册**，一行搞定一个标签。

> 本页讲的是"怎么快速注册"。如果你需要更底层的控制——手动拆管道、反转义、逐字符扫描——请看 [处理器工具函数](zh-CN-处理器工具函数)。
>
> **签名注意：** 本页的 `createPipeHandlers` 回调签名和底层 `TagHandler` 不同。`createPipeHandlers` 帮你预解析了管道参数，所以第一个参数是 `PipeArgs`，不是原始 `tokens` 或 `arg`。底层 `TagHandler` 签名见 [编写标签处理器](zh-CN-编写标签处理器)。

---

## 什么时候用哪个

```
                    "我要注册标签 handler"
                            │
              ┌─────────────┼──────────────┐
              ▼             ▼              ▼
         需要管道参数?    纯包装器?      只声明换行规范化?
         需要多种形式?   （无管道）       （不创建 handler）
              │             │              │
              ▼             ▼              ▼
     createPipeHandlers   createSimple*   declareMultilineTags
     （推荐，万能）       Handlers        （配合 blockTags 用）
                            │
                  ┌─────────┼─────────┐
                  ▼         ▼         ▼
              Inline     Block      Raw
              Handlers   Handlers   Handlers
```

**一句话版本：**

| 辅助函数                         | 干嘛的                                     | 什么时候用                                          |
|------------------------------|-----------------------------------------|------------------------------------------------|
| `createPipeHandlers`         | 一个定义覆盖 inline/raw/block 任意组合，自动帮你解析管道参数 | **大多数标签用这个就对了**                                |
| `createSimpleInlineHandlers` | 传个名字数组，批量生成 inline 包装器                  | `["bold", "italic", "underline"]` 这种不需要参数的简单标签 |
| `createSimpleBlockHandlers`  | 同上，但是 block 形式                          | 简单 block 包装器                                   |
| `createSimpleRawHandlers`    | 同上，但是 raw 形式                            | `["code", "math"]` 这种内容不需要递归解析的                |
| `declareMultilineTags`       | **不创建 handler**，只告诉解析器哪些标签要做换行规范化       | 需要覆盖自动推导时才用，一般不用管                              |

---

## `createPipeHandlers(definitions)`

```ts
function createPipeHandlers<const T extends Record<string, PipeHandlerDefinition>>(
    definitions: T
): { [K in keyof T]: TagHandler }
```

推荐的 handler 辅助函数。每个回调收到预解析好的 `PipeArgs`，你不用自己调 `parsePipeArgs`。

### `PipeHandlerDefinition` 接口

```ts
interface PipeHandlerDefinition {
    inline?: (args: PipeArgs, ctx?: DslContext) => TokenDraft;
    raw?: (args: PipeArgs, content: string, ctx?: DslContext, rawArg?: string) => TokenDraft;
    block?: (args: PipeArgs, content: TextToken[], ctx?: DslContext, rawArg?: string) => TokenDraft;
}
```

三种形式的回调：

- **`inline(args, ctx)`** — `args` 是从 inline 子 token 里按管道拆出来的 `PipeArgs`。没有 `rawArg`，因为 inline 的所有内容都在子
  token 里。
- **`raw(args, content, ctx, rawArg)`** — `args` 从参数字符串解析而来；`content` 是 raw 正文（纯字符串，不递归解析）；
  `rawArg` 是管道解析前的原始参数。
- **`block(args, content, ctx, rawArg)`** — 和 raw 类似，但 `content` 是 `TextToken[]`（已递归解析的 block 正文）。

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

| 方法                              | 一句话                                     |
|---------------------------------|-----------------------------------------|
| `parts`                         | 按管道拆分的原始 token 段                        |
| `has(i)`                        | 第 i 段存在吗？                               |
| `text(i)`                       | 第 i 段的纯文本（已反转义、已修剪）                     |
| `materializedTokens(i)`         | 第 i 段的 token（文本已反转义，但保留结构）              |
| `materializedTailTokens(start)` | 从 start 开始的所有段合并成一个数组——适合"标签内容本身含管道"的场景 |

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
        inline(args: PipeArgs, _ctx?: DslContext): TokenDraft {
            return {
                type: "link",
                url: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
    },

    // Inline + block: $$info(tip)$$ 或 $$info(tip)*\ncontent\n*end$$
    info: {
        inline(args: PipeArgs, _ctx?: DslContext): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
        block(args: PipeArgs, content: TextToken[], _ctx?: DslContext): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: content,
            };
        },
    },

    // 仅 raw: $$code(ts)%\nconst x = 1;\n%end$$
    code: {
        raw(args: PipeArgs, content: string, _ctx?: DslContext): TokenDraft {
            return {
                type: "code",
                lang: args.text(0, "text"),
                value: content,
            };
        },
    },
});
```

---

## `createSimpleInlineHandlers(names)`

```ts
function createSimpleInlineHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

传个标签名数组进去，批量生成 inline handler。每个 handler 自动反转义子 token、包成
`{ type: tagName, value: materializedTokens }`。

```ts
const handlers = createSimpleInlineHandlers(["bold", "italic", "underline"]);
// 等价于手写三个 { inline: (tokens, ctx) => ({ type: "bold", value: materializeTextTokens(tokens, ctx) }) }
```

---

## `createSimpleBlockHandlers(names)`

```ts
function createSimpleBlockHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

批量生成 block handler。每个 handler 直接透传 arg 和已递归解析的 content，不做反转义。输出 `{ type: tagName, arg, value: content }`。

```ts
const handlers = createSimpleBlockHandlers(["info", "warning", "collapse"]);
```

---

## `createSimpleRawHandlers(names)`

```ts
function createSimpleRawHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

批量生成 raw handler。和 block 类似，但 content 是 `string`（不递归解析）。

```ts
const handlers = createSimpleRawHandlers(["code", "math", "latex"]);
```

---

## `declareMultilineTags(names)`

```ts
function declareMultilineTags<const T extends readonly BlockTagInput[]>(
    names: T
): BlockTagInput[]
```

**不创建 handler。** 只声明哪些标签需要换行规范化——剥掉多行标签的开头/结尾换行，让内容不会多出空行。

一般情况下**不需要手动调**，因为解析器会从 handlers 自动推导。只有想覆盖默认行为时才用。

```ts
// 基础用法
blockTags: declareMultilineTags(["info", "warning", "collapse"])

// 精细控制：code 只在 raw 形式中规范化
blockTags: declareMultilineTags([
    "info",
    {tag: "code", forms: ["raw"]},
])
```

---

## 已弃用

| 已弃用                       | 用这个替代                             |
|---------------------------|-----------------------------------|
| `createPipeBlockHandlers` | `createPipeHandlers` + `block` 方法 |
| `createPipeRawHandlers`   | `createPipeHandlers` + `raw` 方法   |
| `createPassthroughTags`   | `createSimpleInlineHandlers`      |
