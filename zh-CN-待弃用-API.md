# 待弃用 API

[Vue 3 渲染](zh-CN-Vue-3-渲染) | [首页](Home)

核心解析 API 是稳定的。下面列的是一些**正在过渡**的工具函数和环境状态 API。
其中大部分仍然从包主入口导出；`withCreateId` 则只作为兼容辅助存在于深路径模块里，并**不**从 root 入口导出。

---

## 一句话总结

旧代码用模块级隐式状态（`withSyntax`、`withCreateId` 等），新代码用 `DslContext` + `ParseOptions` 显式传参。另外有几个冗余的
handler 工厂也被更通用的替代了。

```
旧方式（隐式状态）                   新方式（显式传参）
┌──────────────────────┐          ┌──────────────────────┐
│ withSyntax(syntax,   │    →     │ createParser({        │
│   () => parse(...))  │          │   syntax, handlers    │
│                      │          │ })                    │
│ resetTokenIdSeed()   │    →     │ createId:             │
│                      │          │   createEasyStableId()│
└──────────────────────┘          └──────────────────────┘
```

---

## 时间线

**2026 年 9 月之前不会移除。** `NODE_ENV=production` 时警告被抑制。

---

## 已弃用列表

| 已弃用                       | root 入口导出？ | 用这个替代                                     | 会发警告？ | 为什么弃用      |
|---------------------------|------------|-------------------------------------------|-------|------------|
| `withSyntax`              | 是          | `DslContext` / `createParser({ syntax })` | 是     | 模块级隐式状态    |
| `getSyntax`               | 是          | `DslContext`                              | 是     | 同上         |
| `withTagNameConfig`       | 是          | `ParseOptions.tagName`                    | 是     | 同上         |
| `withCreateId`            | 否          | `DslContext`                              | 是     | 同上；仅深路径兼容  |
| `resetTokenIdSeed`        | 是          | `DslContext.createId`                     | 是     | 模块级 ID 计数器 |
| `createPipeBlockHandlers` | 是          | `createPipeHandlers` + `block`            | 否     | 冗余         |
| `createPipeRawHandlers`   | 是          | `createPipeHandlers` + `raw`              | 否     | 冗余         |
| `createPassthroughTags`   | 是          | `createSimpleInlineHandlers`              | 否     | 命名不清晰      |
| `ParseOptions.mode`       | 不适用        | 直接删掉                                      | 否     | 只有一个值      |

> **说明：** 这里的“已弃用”说的是**兼容层语义**，不代表它们都还能从 `import {...} from "yume-dsl-rich-text"` 取到。
> 当前主入口仍导出的兼容 API 是：`withSyntax`、`getSyntax`、`withTagNameConfig`、`resetTokenIdSeed`、
> `createPipeBlockHandlers`、`createPipeRawHandlers`、`createPassthroughTags`。
> `withCreateId` 仍存在于实现里并会发弃用警告，但它不是 root 入口公开导出。

---

## 迁移示例

### withSyntax → createParser

```ts
// 之前
withSyntax(customSyntax, () => {
    const tokens = parseRichText("...", {handlers});
});

// 之后
const dsl = createParser({syntax: createSyntax(customOverrides), handlers});
const tokens = dsl.parse("...");
```

### resetTokenIdSeed → createEasyStableId

```ts
// 之前
resetTokenIdSeed();
const tokens = parseRichText("...", {handlers});

// 之后
const dsl = createParser({handlers, createId: createEasyStableId()});
const tokens = dsl.parse("...");
```

### createPipeBlockHandlers → createPipeHandlers

```ts
// 之前
const handlers = createPipeBlockHandlers(["info", "warning"]);

// 之后
const handlers = createPipeHandlers({
    info: {
        block: (args, content, ctx, rawArg) => ({
            type: "info",
            arg: rawArg,
            args: args.parts.map((_, i) => args.text(i)),
            value: content,
        }),
    },
    warning: {
        block: (args, content, ctx, rawArg) => ({
            type: "warning",
            arg: rawArg,
            args: args.parts.map((_, i) => args.text(i)),
            value: content,
        }),
    },
});
```

### createPassthroughTags → createSimpleInlineHandlers

```ts
// 之前
const handlers = createPassthroughTags(["bold", "italic"]);

// 之后
const handlers = createSimpleInlineHandlers(["bold", "italic"]);
```
