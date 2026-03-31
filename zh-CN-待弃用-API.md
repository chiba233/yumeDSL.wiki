# 待弃用 API
[Vue 3 渲染](zh-CN-Vue-3-渲染) | [首页](Home)

核心解析 API 是稳定的。部分工具函数和环境状态 API 处于过渡阶段。

## 时间线
在 **2026 年 9 月**之前不会移除。当 NODE_ENV=production 时警告被抑制。

## 弃用警告
环境状态 API 在被用户代码调用时发出一次性 console.warn。parseRichText 的内部调用被抑制。parseStructural 仅在环境状态与默认值不同时发出警告。

## 已弃用导出

| 导出 | 签名 | 替代方案 | 警告 | 原因 |
|--------|-----------|-------------|-------|--------|
| withSyntax | `<T>(syntax: SyntaxConfig, fn: () => T) => T` | DslContext | 是 | 模块级别隐式状态 |
| getSyntax | `() => SyntaxConfig` | DslContext | 是 | 同上 |
| withTagNameConfig | `<T>(config: TagNameConfig, fn: () => T) => T` | 通过 ParseOptions 传入 tagName | 是 | 同上 |
| withCreateId | `<T>(createId: CreateId, fn: () => T) => T` | DslContext | 是 | 同上 |
| resetTokenIdSeed | `() => void` | DslContext.createId | 是 | 模块级别 ID 计数器 |
| createPipeBlockHandlers | `(names) => Record<string, TagHandler>` | createPipeHandlers | 否 | 冗余 |
| createPipeRawHandlers | `(names) => Record<string, TagHandler>` | createPipeHandlers | 否 | 冗余 |
| createPassthroughTags | `(names) => Record<string, TagHandler>` | createSimpleInlineHandlers | 否 | 隐式行为 |
| ParseOptions.mode | "render" | （移除） | 否 | 仅一个值 |

## 迁移示例

### withSyntax -> DslContext

之前（已弃用）：
```ts
import { withSyntax, parseRichText } from "yume-dsl-rich-text";

withSyntax(customSyntax, () => {
    const tokens = parseRichText("...", {handlers});
});
```

之后：
```ts
import { createParser, createSyntax } from "yume-dsl-rich-text";

const dsl = createParser({syntax: createSyntax(customOverrides), handlers});
const tokens = dsl.parse("...");
```

### resetTokenIdSeed -> createEasyStableId

之前（已弃用）：
```ts
import { resetTokenIdSeed, parseRichText } from "yume-dsl-rich-text";

resetTokenIdSeed();
const tokens = parseRichText("...", {handlers});
```

之后：
```ts
import { createParser, createEasyStableId } from "yume-dsl-rich-text";

const dsl = createParser({handlers, createId: createEasyStableId()});
const tokens = dsl.parse("...");
```

### createPipeBlockHandlers -> createPipeHandlers

之前（已弃用）：
```ts
import { createPipeBlockHandlers } from "yume-dsl-rich-text";
const handlers = createPipeBlockHandlers(["info", "warning"]);
```

之后：
```ts
import { createPipeHandlers } from "yume-dsl-rich-text";
const handlers = createPipeHandlers({
    info: {block: true},
    warning: {block: true},
});
```

### createPassthroughTags -> createSimpleInlineHandlers

之前（已弃用）：
```ts
import { createPassthroughTags } from "yume-dsl-rich-text";
const handlers = createPassthroughTags(["bold", "italic"]);
```

之后：
```ts
import { createSimpleInlineHandlers } from "yume-dsl-rich-text";
const handlers = createSimpleInlineHandlers(["bold", "italic"]);
```
