# 待弃用 API

[Vue 3 渲染](zh-CN-Vue-3-渲染) | [首页](Home)

核心解析 API 是稳定的。下面列的是一些**正在过渡**的工具函数和环境状态 API。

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

| 已弃用                       | 用这个替代                                     | 会发警告？ | 为什么弃用      |
|---------------------------|-------------------------------------------|-------|------------|
| `withSyntax`              | `DslContext` / `createParser({ syntax })` | 是     | 模块级隐式状态    |
| `getSyntax`               | `DslContext`                              | 是     | 同上         |
| `withTagNameConfig`       | `ParseOptions.tagName`                    | 是     | 同上         |
| `withCreateId`            | `DslContext`                              | 是     | 同上         |
| `resetTokenIdSeed`        | `DslContext.createId`                     | 是     | 模块级 ID 计数器 |
| `createPipeBlockHandlers` | `createPipeHandlers` + `block`            | 否     | 冗余         |
| `createPipeRawHandlers`   | `createPipeHandlers` + `raw`              | 否     | 冗余         |
| `createPassthroughTags`   | `createSimpleInlineHandlers`              | 否     | 命名不清晰      |
| `ParseOptions.mode`       | 直接删掉                                      | 否     | 只有一个值      |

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
