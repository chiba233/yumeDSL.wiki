# DSL 语法

[快速开始](zh-CN-快速开始) | [API 参考](zh-CN-API-参考)

yume-dsl-rich-text 的标签语法一共三种形式。记住下面这张图就够了：

---

## 三种标签形式

```
┌─ Inline ──────────────────────────────────┐
│  $$bold(Hello $$italic(world)$$)$$        │
│                                           │
│  → 在文本流中开闭                           │
│  → 内容递归解析（嵌套标签会被识别）            │
│  → 最常用：粗体、斜体、链接                   │
│                                           │
│  简写（1.3）：bold(Hello italic(world))    │
│  → 需启用 implicitInlineShorthand          │
│  → 仅 `)` 关闭，无需 `$$` 包裹              │
└───────────────────────────────────────────┘

┌─ Raw ─────────────────────────────────────┐
│  $$code(typescript)%                      │
│  const x = 1;                             │
│  %end$$                                   │
│                                           │
│  → 内容不解析，原样保留                      │
│  → 关闭标记 %end$$ 必须独占一行              │
│  → 适合代码块、数学公式                      │
└───────────────────────────────────────────┘

┌─ Block ───────────────────────────────────┐
│  $$info(Note)*                            │
│  This is $$bold(important)$$ info.        │
│  *end$$                                   │
│                                           │
│  → 内容递归解析（和 inline 一样）             │
│  → 关闭标记 *end$$ 必须独占一行              │
│  → 适合提示框、警告栏、折叠区块               │
└───────────────────────────────────────────┘
```

### 一句话对比

| 形式     | 语法                       | 内容递归解析？ | 关闭方式          | 典型用途       |
|--------|--------------------------|---------|---------------|------------|
| Inline | `$$tag(content)$$`       | 是       | `)$$` 在文本流中   | 粗体、链接、行内标注 |
| Inline 简写 | `tag(content)` | 是       | `)` 在文本流中     | 同上（需启用 `implicitInlineShorthand`，1.3 起） |
| Raw    | `$$tag(arg)% ... %end$$` | 否       | `%end$$` 独占一行 | 代码、数学公式    |
| Block  | `$$tag(arg)* ... *end$$` | 是       | `*end$$` 独占一行 | 提示框、折叠区块   |

---

## 标签名

允许：`a-z`、`A-Z`、`0-9`、`_`、`-`，首字符不能是数字或 `-`。

```
✅ bold  myTag  h1  code_block  custom-tag
❌ 1tag  -tag
```

想允许冒号、点号等？→ [自定义标签名字符](zh-CN-自定义标签名字符)

---

## Inline 标签

```
$$tagName(content)$$
```

最常用的形式。内容递归解析，标签可以嵌套：

```
$$bold(Hello $$italic(beautiful)$$ world)$$
```

→ bold 里面套了一个 italic，完全合法。想嵌多深嵌多深（默认上限 50 层）。

### 隐式 inline 简写

> _1.3 起_ — 需要启用 `implicitInlineShorthand` 选项。

在 inline 参数区内，已注册的标签名可以用更短的 `name(...)` 形式——无需 `$$` 前缀：

```
$$bold(Hello italic(world))$$
```

等价于：

```
$$bold(Hello $$italic(world)$$)$$
```

**规则：**

- 仅在 inline 参数区内生效，顶层文本不受影响。
- 完整 DSL 语法（`$$tag(...)$$`）始终优先于简写。
- 简写参数中的字面括号需要转义：`\(` 和 `\)`。
- 仅 `handlers` 中已注册且支持 inline form 的标签会被识别为简写。

详见 [ParseOptions — `implicitInlineShorthand`](zh-CN-ParseOptions-选项#implicitinlineshorthand) 了解配置方式。

---

## Raw 标签

```
$$tagName(arg)%
raw content — 不会被解析
就算写 $$fake(tags)$$ 也原样保留
%end$$
```

括号里的 `arg` 是可选参数（比如代码语言名）。`%end$$` 必须独占一行。

**例子——代码块：**

```
$$code(typescript)%
function greet(name: string) {
    return `Hello, ${name}!`;
}
%end$$
```

handler 收到：`arg = "typescript"`，`content = "function greet(name: string) {...}"`。

---

## Block 标签

```
$$tagName(arg)*
内容会递归解析——可以在里面用其他标签
*end$$
```

`*end$$` 必须独占一行。用于大块的结构化容器。

**例子——信息提示框：**

```
$$info(Note)*
This is $$bold(important)$$ information.
*end$$
```

---

## 管道参数

在标签的括号里，用 `|` 分隔参数：

```
$$link(Click here | https://example.com)$$
$$link(Click here | https://example.com | _blank)$$
```

raw/block 标签也能用：

```
$$code(typescript | line-numbers)%
const x = 1;
%end$$
```

handler 侧用 `parsePipeArgs` / `PipeArgs` 拆分参数。

### 转义管道

字面的 `|` 用 `\|` 转义：

```
$$tag(a\|b | c)$$
→ 两个参数：  "a|b" 和 "c"
```

---

## 转义序列

反斜杠 `\` 是默认转义字符：

| 写法        | 输出       | 干嘛用              |
|-----------|----------|------------------|
| `\(`      | `(`      | 防止被当成标签开头        |
| `\)`      | `)`      | 防止被当成标签关闭        |
| `\|`      | `\|`     | 防止被当成参数分隔符       |
| `\\`      | `\`      | 输出一个字面反斜杠        |
| `\%end$$` | `%end$$` | 防止被当成 raw 关闭标记   |
| `\*end$$` | `*end$$` | 防止被当成 block 关闭标记 |

转义字符本身可以通过 `SyntaxConfig.escapeChar` 换成别的。详见 [自定义语法](zh-CN-自定义语法)。
