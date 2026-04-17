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

### 5. 大文档增量解析

文档比较大（几十 KB 往上）而且需要按键级别反复解析时，用增量会话避免每次全量重扫结构树。

增量 session 维护的是 **structural 层**（`StructuralNode[]` + `Zone[]`），不是 `TextToken[]`。它的价值在于：每次编辑后你能立刻拿到最新的结构树，用来驱动高亮、outline、lint 等结构级功能，而不需要每次都从零重建。如果你还需要最终渲染用的 `TextToken[]`，对编辑后文本调 `dsl.parse()` 即可。

```ts
import {
    createParser,
    createIncrementalSession,
    createSimpleInlineHandlers,
    createSimpleBlockHandlers,
    createSimpleRawHandlers,
} from "yume-dsl-rich-text";

// ── 1. 准备 handlers 和 parser ──

const handlers = {
    ...createSimpleInlineHandlers(["bold", "italic", "underline"]),
    ...createSimpleBlockHandlers(["info", "warning"]),
    ...createSimpleRawHandlers(["code"]),
};

const dsl = createParser({handlers});

// ── 2. 假设这是编辑器加载时的初始文本 ──

let currentSource = "Hello $$bold(world)$$!\n$$code()%console.log('hi')%end$$";

// ── 3. 建立增量会话 + 首次渲染 ──

const session = createIncrementalSession(currentSource, {handlers});

// 结构树：用于高亮 / outline / lint
let tree = session.getDocument().tree;
updateHighlighting(tree);
updateOutline(tree);

// TextToken[]：用于最终渲染
let tokens = dsl.parse(currentSource);
render(tokens);

// ── 4. 用户编辑：把 "world" 改成 "everyone" ──
//    旧文本: "Hello $$bold(world)$$!..."
//                         ^^^^^
//    startOffset = 14, oldEndOffset = 19, newText = "everyone"

const startOffset = 14;
const oldEndOffset = 19;
const newText = "everyone";

// 拼出编辑后的完整文本
currentSource =
    currentSource.slice(0, startOffset) +
    newText +
    currentSource.slice(oldEndOffset);

// ── 5. 推进增量 session + 重新渲染 ──

const result = session.applyEdit(
    {startOffset, oldEndOffset, newText},
    currentSource,
);

// result.mode: "incremental" | "full-fallback"

// 结构树已增量更新（大文档下比全量快数倍到 10 倍）
tree = result.doc.tree;
updateHighlighting(tree);
updateOutline(tree);

// TextToken[] 仍然走 dsl.parse()（它本身就很快）
tokens = dsl.parse(currentSource);
render(tokens);
// [
//   { type: "text", value: "Hello " },
//   { type: "bold", value: [{ type: "text", value: "everyone" }] },
//   { type: "text", value: "!\n" },
//   { type: "code", value: "console.log('hi')" },
// ]
```

- session 会自动选择增量或全量——增量安全时走增量，否则静默回退全量，调用方不用操心。
- 如果还需要知道"这次具体改了哪些结构"，改用 `session.applyEditWithDiff(...)`，返回值多一个 `diff` 字段。
- 不信任缓存时随时调 `session.rebuild(newSource)` 强制全量重建。

详见 [增量解析](zh-CN-增量解析)。

---

## 接下来读什么

1. **[DSL 语法](zh-CN-DSL-语法)** — 三种标签形式、管道参数、转义
2. **[API 参考](zh-CN-API-参考)** — createParser、parseRichText、parseStructural 等
3. **[处理器辅助函数](zh-CN-处理器辅助函数)** — 批量注册标签的工厂函数
4. **[编写标签处理器](zh-CN-编写标签处理器)** — 手写 handler 的详细指南
5. **[导出一览](zh-CN-导出一览)** — 所有导出的函数、类型、常量
