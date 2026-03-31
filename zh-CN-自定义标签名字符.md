# 自定义标签名字符

[自定义语法](zh-CN-自定义语法) | [处理器辅助函数](zh-CN-处理器辅助函数)

---

## 概述

默认情况下，标签名允许 `a-z`、`A-Z`、`0-9`、`_`、`-`（第一个字符不能是数字或 `-`）。`createTagNameConfig` 函数和 `tagName` 选项让你可以覆盖这些规则，以支持命名空间标签、数字开头标签或任何其他命名约定。

---

## `createTagNameConfig(overrides?)`

```ts
function createTagNameConfig(overrides?: Partial<TagNameConfig>): TagNameConfig
```

控制解析器在标签名中接受哪些字符。与 `DEFAULT_TAG_NAME` 进行部分合并——只需提供你想更改的函数，其余回退到默认值。

### 参数

| 参数        | 类型                      | 描述                                                                   |
|-------------|---------------------------|------------------------------------------------------------------------|
| `overrides` | `Partial<TagNameConfig>`  | 可选。包含要覆盖的 `isTagStartChar` 和/或 `isTagChar` 函数的部分对象。 |

### 返回值

一个完整的 `TagNameConfig` 对象，包含两个已定义的函数：

```ts
interface TagNameConfig {
    /** 判断一个字符是否可以作为标签名的开头。 */
    isTagStartChar: (char: string) => boolean;
    /** 判断一个字符是否可以出现在标签名首字符之后。 */
    isTagChar: (char: string) => boolean;
}
```

---

## `DEFAULT_TAG_NAME`

| 函数             | 默认接受的字符                 | 角色                      | 匹配示例                      |
|------------------|-------------------------------|---------------------------|-------------------------------|
| `isTagStartChar` | `a-z`、`A-Z`、`_`            | 标签的第一个字符          | `$$bold(` -- `b`              |
| `isTagChar`      | `a-z`、`A-Z`、`0-9`、`_`、`-` | 后续字符                | `$$my-tag(` -- `y`、`-`、`t`、`a`、`g` |

两个函数都接收单个字符（长度为 1 的字符串）并返回 `boolean`。

在位置 0 处不被 `isTagStartChar` 接受的字符会导致解析器完全跳过潜在标签（视为纯文本）。在后续位置不被 `isTagChar` 接受的字符会导致标签名在该点结束。

---

## 示例

### 示例 1：允许标签名中使用冒号（`ui:button`）

默认情况下，`$$ui:button(...)$$` 会失败，因为 `:` 不在 `isTagChar` 中。要允许命名空间标签名：

```ts
import { createParser, createTagNameConfig } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        "ui:button": {
            inline: (value, _ctx) => ({ type: "ui:button", value }),
        },
    },
    // 只覆盖 isTagChar——isTagStartChar 保持默认。
    tagName: createTagNameConfig({
        isTagChar: (char) => /[A-Za-z0-9_-]/.test(char) || char === ":",
    }),
});

dsl.parse("Click $$ui:button(Submit)$$");
// [
//   { type: "text", value: "Click ", id: "rt-0" },
//   { type: "ui:button",
//     value: [{ type: "text", value: "Submit", id: "rt-1" }],
//     id: "rt-2" },
// ]
```

### 示例 2：允许数字开头（`1tag`）

默认情况下，`$$1tag(...)$$` 会失败，因为数字不在 `isTagStartChar` 中。要允许数字开头的标签名：

```ts
import { parseRichText } from "yume-dsl-rich-text";

parseRichText("$$1tag(hello)$$", {
    handlers: {
        "1tag": {
            inline: (v, _ctx) => ({ type: "1tag", value: v }),
        },
    },
    tagName: {
        isTagStartChar: (char) => /[A-Za-z0-9_]/.test(char),
    },
});
// [
//   { type: "1tag",
//     value: [{ type: "text", value: "hello", id: "rt-0" }],
//     id: "rt-1" },
// ]
```

请注意这里只覆盖了 `isTagStartChar`。`isTagChar` 保持其默认值（`a-z`、`A-Z`、`0-9`、`_`、`-`）。

### 示例 3：直接部分对象 vs `createTagNameConfig`

你可以直接将普通部分对象传递给 `tagName` 选项——`createTagNameConfig` 是可选的，只是为合并提供了一个便捷的包装器：

**使用 `createTagNameConfig`（显式合并）：**

```ts
const dsl = createParser({
    handlers: { /* ... */ },
    tagName: createTagNameConfig({
        isTagChar: (char) => /[A-Za-z0-9_-]/.test(char) || char === ":",
    }),
});
```

**使用普通部分对象（由解析器隐式合并）：**

```ts
const dsl = createParser({
    handlers: { /* ... */ },
    tagName: {
        isTagChar: (char) => /[A-Za-z0-9_-]/.test(char) || char === ":",
    },
});
```

两者是等价的。当你直接将部分对象传递给 `tagName` 时，解析器内部会调用 `createTagNameConfig(options.tagName)` 以从 `DEFAULT_TAG_NAME` 填充缺失的函数。

### 示例 4：允许点号用于版本式标签（`v2.1`）

```ts
import { createParser, createTagNameConfig } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        "v2.1": {
            inline: (v, _ctx) => ({ type: "version-note", version: "2.1", value: v }),
        },
    },
    tagName: createTagNameConfig({
        isTagStartChar: (char) => /[A-Za-z0-9_]/.test(char),
        isTagChar: (char) => /[A-Za-z0-9_.\-]/.test(char),
    }),
});

dsl.parse("See $$v2.1(release notes)$$");
```

---

## 注意事项

- `createTagNameConfig` 是一个纯工具函数——不会修改任何全局状态。
- `tagName` 选项可用于所有解析器入口：`createParser`、`parseRichText`、`stripRichText`、`parseStructural`。
- 使用 `createParser` 时，`tagName` 选项与按调用覆盖进行一层深合并（自 1.0.11 起）。如果 `defaults.tagName` 和 `overrides.tagName` 都存在，覆盖的函数优先，未指定的函数回退到默认值。
- 标签名验证只控制*解析器*接受哪些字符。它不会对照 `handlers` 映射进行验证——一个语法上有效但没有注册 handler 的标签名只会降级为纯文本。
