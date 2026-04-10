# 快速开始

[Home](Home) | 下一步：[DSL 语法](zh-CN-DSL-语法)

## 安装

```bash
npm install yume-dsl-rich-text   # 或 pnpm add / yarn add
```

## 三步上手

### 1. 创建解析器

```ts
import {
    createParser,
    createSimpleInlineHandlers,
    createSimpleBlockHandlers,
    createSimpleRawHandlers,
} from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        ...createSimpleInlineHandlers(["bold", "italic", "underline", "strike"]),
        ...createSimpleBlockHandlers(["info", "warning"]),
        ...createSimpleRawHandlers(["code"]),
    },
});
```

用到了什么：

| 辅助函数                         | 创建什么                      | 对应语法                     |
|------------------------------|---------------------------|--------------------------|
| `createSimpleInlineHandlers` | inline handler（透传子 token） | `$$tag(content)$$`       |
| `createSimpleBlockHandlers`  | block handler（递归解析内容）     | `$$tag(arg)* ... *end$$` |
| `createSimpleRawHandlers`    | raw handler（原样捕获内容）       | `$$tag(arg)% ... %end$$` |

### 2. 解析

```ts
const tokens = dsl.parse("Hello $$bold(world)$$!");
```

结果：

```ts
[
    {type: "text", value: "Hello ", id: "rt-0"},
    {
        type: "bold",
        value: [{type: "text", value: "world", id: "rt-1"}],
        id: "rt-2",
    },
    {type: "text", value: "!", id: "rt-3"},
]
```

每个 token：

- `type` — 纯文本是 `"text"`，标签节点是 handler 返回的类型（通常就是标签名）
- `value` — 文本 token 是字符串，inline/block 标签是子 token 数组
- `id` — 解析内唯一标识

> **关于 `ctx`：** 你会在示例里看到 handler 回调带一个 `ctx` 参数。不需要知道它是什么——解析器传给你的，照着写就行。想深入了解的看 [DslContext](zh-CN-DslContext)。

### 3. 提取纯文本

```ts
const plain = dsl.strip("Hello $$bold(world)$$!");
// "Hello world!"
```

搜索索引、纯文本预览、无障碍回退都能用。

### 4. 使用简写语法（1.3 起）

在 inline 标签参数内部，可以省略 `$$...$$` 包裹，使用 `tag(...)` 简写：

```ts
const dsl = createParser({
    handlers: {
        ...createSimpleInlineHandlers(["bold", "italic"]),
    },
    implicitInlineShorthand: true,   // 或 ["bold", "italic"] 白名单
});

const tokens = dsl.parse("$$bold(Hello italic(world))$$");
// 等价于 "$$bold(Hello $$italic(world)$$)$$"
// 简写只在 inline 参数内部生效，根级仍需完整语法
```

- 简写仅在 inline 参数上下文内生效，根级文本不会触发简写
- 完整 DSL 语法（`$$tag(...)$$`）始终优先于简写
- 字面括号用 `\(` / `\)` 转义
- 仅 `handlers` 中注册的 inline 标签会被识别

详见 [DSL 语法 — 隐式 inline 简写](zh-CN-DSL-语法#隐式-inline-简写) 和 [ParseOptions — `implicitInlineShorthand`](zh-CN-ParseOptions-选项#implicitinlineshorthand)。

---

## 接下来读什么

1. **[DSL 语法](zh-CN-DSL-语法)** — 三种标签形式、管道参数、转义
2. **[API 参考](zh-CN-API-参考)** — createParser、parseRichText、parseStructural 等
3. **[处理器辅助函数](zh-CN-处理器辅助函数)** — 批量注册标签的工厂函数
4. **[编写标签处理器](zh-CN-编写标签处理器)** — 手写 handler 的详细指南
5. **[导出一览](zh-CN-导出一览)** — 所有导出的函数、类型、常量
