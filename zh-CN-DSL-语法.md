# DSL 语法

[快速开始](zh-CN-快速开始) | [API 参考](zh-CN-API-参考)

yume-dsl-rich-text 使用简洁、无歧义的标签语法，包含三种形式：**inline**、**raw** 和 **block**。所有分隔符均可通过 [自定义语法](zh-CN-自定义语法) 配置。

---

## 标签名

标签名遵循以下规则：

- 允许的字符：`a-z`、`A-Z`、`0-9`、`_`、`-`
- 首字符**不能**是数字或 `-`

合法示例：`bold`、`myTag`、`h1`、`code_block`、`custom-tag`

非法示例：`1tag`（以数字开头）、`-tag`（以连字符开头）

标签名字符可通过 `createTagNameConfig` 自定义（参见 [自定义语法](zh-CN-自定义语法)）。

---

## 标签形式

### Inline 标签

```
$$tagName(content)$$
```

- 内容会被**递归解析** -- 内容中的标签会被识别并解析。
- 在文本流中开闭。无特殊换行要求。
- 这是最常用的形式，用于文本级标记如粗体、斜体和链接。

**简单示例：**

```
$$bold(Hello world)$$
```

**嵌套示例 -- inline 标签可以互相嵌套：**

```
$$bold(Hello $$italic(beautiful)$$ world)$$
```

这会生成一个 bold token，包含一个文本节点、一个 italic token 和另一个文本节点。

**深度嵌套示例：**

```
$$bold(A $$italic(B $$underline(C)$$ D)$$ E)$$
```

### Raw 标签

```
$$tagName(arg)%
raw content here — not parsed
anything goes, even $$fake(tags)$$
%end$$
```

- 内容**不会**被递归解析。标记之间的所有内容会被逐字捕获为字符串。
- 关闭标记 `%end$$` 必须**独占一行**（允许前后有空白字符）。
- 括号中的 `arg` 是可选的，通常携带元数据（例如代码块的语言名称）。

**示例 -- 代码块：**

```
$$code(typescript)%
function greet(name: string) {
    return `Hello, ${name}!`;
}
%end$$
```

Handler 接收到 `arg = "typescript"` 和 `content = "function greet(name: string) {\n    return \`Hello, ${name}!\`;\n}"`。

### Block 标签

```
$$tagName(arg)*
block content here — parsed recursively
*end$$
```

- 内容**会**被递归解析，与 inline 标签相同。
- 关闭标记 `*end$$` 必须**独占一行**。
- 用于较大的结构化容器，如提示框、警告栏或可折叠区块。

**示例 -- 信息提示框，包含嵌套的 inline 标签：**

```
$$info(Note)*
This is $$bold(important)$$ information.
*end$$
```

---

## Pipe 参数

在任何标签的开括号内，`|` 字符用于分隔参数：

```
$$link(Click here|https://example.com)$$
```

Handler 接收完整的参数字符串，可使用 `parsePipeArgs` 或 `PipeArgs` 辅助工具将其拆分为各个参数。

**多个参数：**

```
$$link(Click here|https://example.com|_blank)$$
```

**Raw/block 标签中的 pipe 参数：**

```
$$code(typescript|line-numbers)%
const x = 1;
%end$$
```

**转义字面 pipe 字符：**

使用 `\|` 来包含不应被视为分隔符的 pipe 字符：

```
$$tag(a\|b|c)$$
```

这会产生两个参数：`a|b` 和 `c`。

---

## 转义序列

反斜杠 `\` 是默认的转义字符。在 DSL 内容中识别以下转义序列：

| 序列 | 产生 | 用途 |
|---|---|---|
| `\(` | 字面 `(` | 防止打开标签参数 |
| `\)` | 字面 `)` | 防止关闭标签参数 |
| `\|` | 字面 `|` | 防止 pipe 参数分隔 |
| `\\` | 字面 `\` | 产生一个字面反斜杠 |
| `\%end$$` | 字面 `%end$$` | 防止 raw 标签关闭标记 |
| `\*end$$` | 字面 `*end$$` | 防止 block 标签关闭标记 |

### 可配置转义字符

转义字符默认为 `\`，但可通过 `SyntaxConfig` 中的 `escapeChar` 字段更改。例如，设置 `escapeChar: "~"` 后，`~(`、`~)`、`~|` 和 `~~` 将成为识别的转义序列。

详见 [自定义语法](zh-CN-自定义语法) 了解完整的语法配置。

---

## 总结

| 形式 | 语法 | 递归解析 | 关闭标记 |
|---|---|---|---|
| Inline | `$$tag(content)$$` | 是 | `)$$` 在文本流中 |
| Raw | `$$tag(arg)% ... %end$$` | 否 | `%end$$` 独占一行 |
| Block | `$$tag(arg)* ... *end$$` | 是 | `*end$$` 独占一行 |
