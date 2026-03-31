# 快速开始

[Home](Home) | 下一步：[DSL 语法](zh-CN-DSL-语法)

## 安装

```bash
# npm
npm install yume-dsl-rich-text

# pnpm
pnpm add yume-dsl-rich-text

# yarn
yarn add yume-dsl-rich-text
```

## 快速上手

### 1. 创建带处理器的解析器

使用内置 helper 工厂函数声明标签处理器和多行标签，然后传入 `createParser`：

```ts
import {
    createParser,
    createSimpleInlineHandlers,
    createSimpleBlockHandlers,
    createSimpleRawHandlers,
    declareMultilineTags,
} from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        // Inline tags: $$bold(text)$$, $$italic(text)$$, etc.
        ...createSimpleInlineHandlers(["bold", "italic", "underline", "strike"]),

        // Block tags: $$info(title)* ... *end$$, $$warning(title)* ... *end$$
        ...createSimpleBlockHandlers(["info", "warning"]),

        // Raw tags: $$code(lang)% ... %end$$
        ...createSimpleRawHandlers(["code"]),
    },
    // 声明哪些标签使用多行内容（block 和 raw 形式）。
    // 这会为这些标签启用换行符归一化。
    blockTags: declareMultilineTags(["info", "warning", "code"]),
});
```

**各 helper 的作用：**

| Helper | 创建内容 | 标签形式 |
|---|---|---|
| `createSimpleInlineHandlers(names)` | 透传子 token 的 inline handler | `$$tag(content)$$` |
| `createSimpleBlockHandlers(names)` | 递归解析内容的 block handler | `$$tag(arg)* ... *end$$` |
| `createSimpleRawHandlers(names)` | 逐字捕获内容的 raw handler | `$$tag(arg)% ... %end$$` |
| `declareMultilineTags(names)` | 用于换行符归一化的 block 标签查找表 | 供 block 和 raw 标签使用 |

### 2. 解析

调用 `dsl.parse()` 将 DSL 标记转换为 token 树：

```ts
const tokens = dsl.parse("Hello $$bold(world)$$!");
```

结果是一个 token 数组：

```ts
[
    { type: "text", value: "Hello ", id: "rt-0" },
    {
        type: "bold",
        value: [
            { type: "text", value: "world", id: "rt-1" }
        ],
        id: "rt-2"
    },
    { type: "text", value: "!", id: "rt-3" },
]
```

每个 token 包含：
- `type` -- 纯文本为 `"text"`，handler 生成的 token 为标签名。
- `value` -- 文本 token 为字符串，inline/block 标签为子 token 数组。
- `id` -- 解析局部的唯一标识符（如 `"rt-0"`、`"rt-1"`、...）。

### 3. 提取纯文本

调用 `dsl.strip()` 仅提取文本内容，丢弃所有标记：

```ts
const plain = dsl.strip("Hello $$bold(world)$$!");
// "Hello world!"
```

这在搜索索引、纯文本预览或无障碍回退场景中非常有用。

## 推荐阅读顺序

1. **快速开始**（当前页面）
2. **[DSL 语法](zh-CN-DSL-语法)** -- 了解三种标签形式（inline、raw、block）、pipe 参数和转义序列。
3. **[API 参考](zh-CN-API-参考)** -- `createParser`、`parseRichText`、`stripRichText`、`parseStructural` 和 `printStructural` 的完整文档。
4. **[处理器辅助函数](zh-CN-处理器辅助函数)** -- 批量 handler 工厂函数（`createSimpleInlineHandlers`、`createPipeHandlers` 等）和 `declareMultilineTags`。
5. **[编写标签处理器](zh-CN-编写标签处理器)** -- 如何编写自定义 `TagHandler` 对象，包含 `inline`、`raw` 和 `block` 方法。
6. **[导出一览](zh-CN-导出一览)** -- 包导出的所有函数、类型和常量的完整列表。
