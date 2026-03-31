# 自定义语法

[API 参考](zh-CN-API-参考) | [自定义标签名字符](zh-CN-自定义标签名字符)

---

## 概述

每个语法 token——前缀、开/闭定界符、管道分隔符、转义字符和 block/raw 标记——都可以通过 `options.syntax` 覆盖。这让你可以使 DSL 适配任何宿主标记而不产生冲突。

```ts
import { createEasySyntax, parseRichText } from "yume-dsl-rich-text";

const syntax = createEasySyntax({ tagPrefix: "@@" });
// endTag、rawClose、blockClose 会自动派生: ")@@"、"%end@@"、"*end@@"

const tokens = parseRichText("@@bold(hello)@@", {
    syntax,
    handlers: {
        bold: {
            inline: (tokens, _ctx) => ({ type: "bold", value: tokens }),
        },
    },
});
```

---

## 默认语法

下图展示了每个 token 在三种标签形式中的位置：

```text
Inline:   $$tag(content)$$
               ↑       ↑
          tagOpen(  endTag)$$

Nested:   $$tag(fn(x) text)$$
                  ↑ ↑
          tagOpen(  tagClose)   <-- 深度追踪保持内部括号平衡

With arg: $$tag(arg | content)$$
                    ↑
               tagDivider |

Raw:      $$tag(arg)%
                   ↑  raw 内容（不解析）
              rawOpen)%
          %end$$
          ↑
          rawClose

Block:    $$tag(arg)*
                   ↑  block 内容（递归解析）
             blockOpen)*
          *end$$
          ↑
          blockClose

Escape:   \)  \\  \|
          ↑
          escapeChar \
```

### `DEFAULT_SYNTAX` 值

```ts
import { DEFAULT_SYNTAX } from "yume-dsl-rich-text";

DEFAULT_SYNTAX.tagPrefix   === "$$"       // 标签起始标记
DEFAULT_SYNTAX.tagOpen     === "("        // 打开标签参数/内容
DEFAULT_SYNTAX.tagClose    === ")"        // 与 tagOpen 配对用于嵌套括号深度匹配
DEFAULT_SYNTAX.tagDivider  === "|"        // 分隔 (...) 内的管道参数
DEFAULT_SYNTAX.endTag      === ")$$"      // 关闭 inline 标签
DEFAULT_SYNTAX.rawOpen     === ")%"       // 从参数切换到 raw 内容
DEFAULT_SYNTAX.blockOpen   === ")*"       // 从参数切换到 block 内容
DEFAULT_SYNTAX.rawClose    === "%end$$"   // 关闭 raw 标签（必须独占一行）
DEFAULT_SYNTAX.blockClose  === "*end$$"   // 关闭 block 标签（必须独占一行）
DEFAULT_SYNTAX.escapeChar  === "\\"       // 将下一个语法 token 字面转义
```

> **警告：** 语法 token 必须保持彼此可区分。如果两个 token 配置为相同的字符串，行为是未定义的。

---

## Token 依赖关系

解析器在某些 token 之间存在硬耦合。违反这些约束将导致标签停止工作。

| Token        | 约束                                                    | 原因                                                                                                                          |
|--------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `tagClose`   | **`endTag`、`rawOpen`、`blockOpen` 必须以它开头**       | `getTagCloserType` 从 `findTagArgClose` 停止的位置匹配这三者——该位置指向 `tagClose`                                           |
| `tagOpen`    | 必须与 `tagClose` 配对                                  | `findTagArgClose` 对 `tagOpen`/`tagClose` 计数以进行嵌套深度匹配                                                              |
| `endTag`     | 必须以 `tagClose` 开头                                  | 参见上方 `tagClose`                                                                                                           |
| `rawOpen`    | 必须以 `tagClose` 开头                                  | 参见上方 `tagClose`                                                                                                           |
| `blockOpen`  | 必须以 `tagClose` 开头                                  | 参见上方 `tagClose`                                                                                                           |
| `tagPrefix`  | --                                                      | 独立                                                                                                                          |
| `rawClose`   | --                                                      | 独立（整行匹配）                                                                                                              |
| `blockClose` | --                                                      | 独立（整行匹配）                                                                                                              |
| `tagDivider` | --                                                      | 独立                                                                                                                          |
| `escapeChar` | --                                                      | 独立                                                                                                                          |

关键不变量是：`endTag`、`rawOpen` 和 `blockOpen` **必须都以 `tagClose` 开头**。这是因为解析器在参数区域内平衡嵌套的 `tagOpen`/`tagClose` 对后，会停在一个 `tagClose` 字符处，然后向前查看以确定标签形式。如果这些复合 token 不以 `tagClose` 开头，前瞻将永远无法匹配。

---

## `createEasySyntax(overrides?)` -- 推荐

```ts
function createEasySyntax(overrides?: Partial<SyntaxInput>): SyntaxConfig
```

更改基础 token，复合 token 会自动保持同步。这是自定义语法的**推荐**方式。接受 `SyntaxInput` 的任意子集——基础 token 驱动派生，显式的复合覆盖优先。

### 基础 token（你设置的）

| Token         | 默认值  | 描述                           |
|---------------|---------|--------------------------------|
| `tagPrefix`   | `$$`    | 标签起始标记                   |
| `tagOpen`     | `(`     | 打开参数/内容区域              |
| `tagClose`    | `)`     | 关闭平衡括号区域               |
| `tagDivider`  | `|`     | 管道参数分隔符                 |
| `escapeChar`  | `\`     | 转义字符                       |

### 复合 token（自动派生）

| Token        | 派生规则                                | 默认结果       |
|--------------|-----------------------------------------|----------------|
| `endTag`     | `tagClose` + `tagPrefix`               | `)$$`          |
| `rawOpen`    | `tagClose` + `%`                       | `)%`           |
| `blockOpen`  | `tagClose` + `*`                       | `)*`           |
| `rawClose`   | `%` + `end` + `tagPrefix`             | `%end$$`       |
| `blockClose` | `*` + `end` + `tagPrefix`             | `*end$$`       |

`%` 和 `*` 标记以及 `end` 关键字是派生的固定部分。只有 `tagClose` 和 `tagPrefix` 会从你的覆盖中替换。

### 示例

**更改前缀——复合 token 跟随变化：**

```ts
import { createEasySyntax } from "yume-dsl-rich-text";

createEasySyntax({ tagPrefix: "@@" });
// endTag     → ")@@"
// rawClose   → "%end@@"
// blockClose → "*end@@"
// rawOpen、blockOpen 不变: ")%"、")*"
```

**更改前缀和闭合符——复合 token 同时适配两者：**

```ts
createEasySyntax({ tagPrefix: "@@", tagClose: "]" });
// endTag     → "]@@"
// rawOpen    → "]%"
// blockOpen  → "]*"
// rawClose   → "%end@@"
// blockClose → "*end@@"
```

**只更改分隔符：**

```ts
createEasySyntax({ tagDivider: ";" });
// 所有复合 token 保持默认值
// 只有管道分隔符改变: $$tag(arg1;arg2)$$
```

**显式复合覆盖优先于派生：**

```ts
createEasySyntax({
    tagPrefix: "@@",
    rawClose: "<<ENDRAW>>",  // 显式——此 token 跳过派生
});
// endTag     → ")@@"        (派生)
// rawClose   → "<<ENDRAW>>" (显式覆盖优先)
// blockClose → "*end@@"     (派生)
```

### 当派生无法满足需求时

如果你的协议是不规则的——例如 `rawOpen: "<raw>"` 或 raw/block 形式使用不同的关闭关键字——派生无法产生正确的 token。请改用 `createSyntax` 并手动指定每个 token。

---

## `createSyntax(overrides?)` -- 底层

```ts
function createSyntax(overrides?: Partial<SyntaxInput>): SyntaxConfig
```

与 `DEFAULT_SYNTAX` 的简单浅合并。**无自动派生，无验证。** 仅在需要对每个 token 进行完全手动控制时使用。

```ts
import { createSyntax } from "yume-dsl-rich-text";

const syntax = createSyntax({ tagPrefix: "@@", endTag: ")@@" });
// 你必须自己更新 endTag、rawClose、blockClose——无自动派生
```

如果你只覆盖 `tagPrefix` 而不更新 `endTag`/`rawClose`/`blockClose`，inline 标签将无法正确关闭，因为 `endTag` 仍为 `)$$` 而标签以 `@@` 打开。

### 计算的 `escapableTokens`

内部，`createSyntax` 还会计算 `escapableTokens` 数组——一个去重的、所有可转义语法 token 的列表，按长度降序排列：

```ts
interface SyntaxConfig extends SyntaxInput {
    escapableTokens: string[];
}
```

`escapableTokens` 中包含的 token 有：`endTag`、`rawOpen`、`blockOpen`、`rawClose`、`blockClose`、`tagOpen`、`tagClose`、`tagDivider`、`escapeChar`。它们按最长优先排列，以便转义扫描器在每个位置匹配尽可能长的 token。

### 完全手动示例

```ts
const syntax = createSyntax({
    tagPrefix: "<<",
    tagOpen: "[",
    tagClose: "]",
    tagDivider: ";",
    endTag: "]>>",
    rawOpen: "]#",
    blockOpen: "]*",
    rawClose: "#end>>",
    blockClose: "*end>>",
    escapeChar: "~",
});
// 解析: <<bold[hello]>>  <<code[ts]#\nconst x = 1;\n#end>>
```

### 关于环境状态和并发的说明

内部，`parseRichText` 为了向后兼容在 handler 工具函数调用中保留了模块级环境包装（`withSyntax` / `withCreateId`）。这对于正常的同步调用是安全的，但如果你在并发异步请求流中共享一个模块实例，请仔细隔离解析器工作——或者显式将 `DslContext` 传递给所有 handler 工具函数以消除环境依赖。
