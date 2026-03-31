# 处理器工具函数

[编写标签处理器](zh-CN-编写标签处理器) | [Token 结构](zh-CN-Token-结构)

写 handler 时用到的辅助函数。分两层：**日常**的够用了，**高级**的是日常函数的底层积木。

---

## 全景图：谁调谁

```
你的 handler 代码
    │
    ├─ parsePipeArgs(tokens, ctx)      ← 把 inline token 按管道拆分
    │      └─ splitTokensByPipe        ← 底层：逐字符扫描、转义处理
    │
    ├─ parsePipeTextArgs(text, ctx)    ← 同上，但输入是字符串（raw/block 的 arg）
    │      └─ createTextToken → parsePipeArgs
    │
    ├─ parsePipeTextList(text, ctx)    ← 管道分割 → 纯字符串数组
    │      └─ parsePipeTextArgs
    │
    ├─ extractText(tokens)             ← 从 token 树提取纯文本
    │
    ├─ createTextToken(value, ctx)     ← 手动造一个文本 token
    │      └─ createToken
    │
    └─ materializeTextTokens(tokens)   ← 递归反转义文本叶子
           └─ unescapeInline
                  └─ readEscaped
                        └─ readEscapedSequence  ← 最底层：字符级转义扫描
```

### 快速选择

| 你想干嘛                              | 用什么                                 |
|-----------------------------------|-------------------------------------|
| inline handler 里拆管道参数             | `parsePipeArgs(tokens, ctx)`        |
| raw/block handler 里拆 arg 字符串的管道参数 | `parsePipeTextArgs(arg ?? "", ctx)` |
| 只要纯字符串数组，不要 token                 | `parsePipeTextList(text, ctx)`      |
| 从 token 树提纯文本（搜索/展示用）             | `extractText(tokens)`               |
| 手动造一个文本 token                     | `createTextToken(value, ctx)`       |

---

## 日常工具函数

---

### `parsePipeArgs(tokens, ctx?)`

```ts
function parsePipeArgs(tokens: TextToken[], ctx?: DslContext): PipeArgs
```

按管道分隔符拆分 inline token，返回 `PipeArgs` 视图。你可以用 `.text(0)` 拿纯文本，用 `.materializedTokens(0)` 拿反转义后的 token。

```ts
const linkHandler: TagHandler = {
    inline: (tokens, ctx) => {
        const args = parsePipeArgs(tokens, ctx);
        return {
            type: "link",
            url: args.text(0),
            value: args.materializedTailTokens(1),
        };
    },
};
```

**边界情况：** 空 tokens → 一个空段；没有管道 → 整体是一段；转义的 `\|` 不拆。

---

### `parsePipeTextArgs(text, ctx?)`

```ts
function parsePipeTextArgs(text: string, ctx?: DslContext): PipeArgs
```

和 `parsePipeArgs` 一样，但接受字符串。在 raw/block handler 里用。

```ts
const codeHandler: TagHandler = {
    raw: (arg, content, ctx) => {
        const args = parsePipeTextArgs(arg ?? "", ctx);
        return { type: "code", lang: args.text(0, "text"), value: content };
    },
};
```

---

### `parsePipeTextList(text, ctx?)`

```ts
function parsePipeTextList(text: string, ctx?: DslContext): string[]
```

管道分割 → 纯字符串数组。不涉及 token，最简单的一种。

```ts
parsePipeTextList("ts | Demo | Label");
// → ["ts", "Demo", "Label"]

parsePipeTextList("a \\| b | c");
// → ["a | b", "c"]  — 转义管道不拆
```

---

### `extractText(tokens?)`

```ts
function extractText(tokens?: TextToken[]): string
```

递归拼出 token 树里的所有纯文本。**不反转义**（`\|` 原样输出）、**不保留结构**（bold 和纯文本贡献同样的字符串）。

```ts
const tokens = parseRichText("Hello $$bold(world)$$", { handlers });
extractText(tokens);
// → "Hello world"
```

要反转义的纯文本？用 `unescapeInline(extractText(tokens), ctx)` 或 `PipeArgs.text()`。

---

### `createTextToken(value, ctx?)`

```ts
function createTextToken(value: string, ctx?: DslContext): TextToken
```

手动造一个 `{ type: "text", value, id }` 的文本 token。在 handler 里需要插入分隔符 token 时用。

```ts
const separator = createTextToken(" | ", ctx);
```

---

## 高级工具函数

日常函数的底层积木。需要更低级别控制时才用。

---

### `splitTokensByPipe(tokens, ctx?)`

```ts
function splitTokensByPipe(tokens: TextToken[], ctx?: DslContext): TextToken[][]
```

不带 `PipeArgs` 包装的原始管道分割。逐字符扫描文本 token，遇到管道就拆。

**行为细节：**
- 转义管道 `\|` 不拆，保留转义形式
- 管道后面的空白被吃掉（`"a | b"` → `["a "]` + `["b"]`）
- 能产生空段（`"a || b"` → 三段）
- 非文本 token 不扫描，原样归入当前段

大多数情况用 `parsePipeArgs` 就够了。

---

### `materializeTextTokens(tokens, ctx?)`

```ts
function materializeTextTokens(tokens: TextToken[], ctx?: DslContext): TextToken[]
```

递归反转义文本叶子节点：`\|` → `|`，`\)$$` → `)$$`，等等。

**为什么叫"物化"？** 解析过程中，文本 token 故意保留转义序列（这样管道分割才能区分真管道和转义管道）。物化是最终把转义解析成字面值的步骤。

**为什么跳过非文本 token？** raw-code 里的 `\n` 是真 JavaScript，不是 DSL 转义。只处理 `type === "text"` 的 token 才安全。

---

### `unescapeInline(str, ctx?)`

```ts
function unescapeInline(str: string, ctx?: DslContext | SyntaxConfig): string
```

反转义字符串中所有 DSL 转义序列。从左到右扫描，每次消耗一个"输出单元"。

```ts
unescapeInline("hello \\) world");  // → "hello ) world"
unescapeInline("a \\| b \\| c");    // → "a | b | c"
unescapeInline("path\\to\\file");   // → "path\\to\\file"  （t 不是可转义 token，原样保留）
```

---

### `readEscapedSequence(text, i, ctx?)`

```ts
function readEscapedSequence(text: string, i: number, ctx?): [string | null, number]
```

字符级转义扫描器。在位置 `i` 检查是不是转义序列的开头。

- 找到转义 → `[转义的字面值, 序列结束位置]`
- 不是转义 → `[null, i]`（位置不变，调用者自己推进）

```ts
readEscapedSequence("hello \\| world", 6);  // → ["|", 8]
readEscapedSequence("hello \\| world", 0);  // → [null, 0]
```

---

### `readEscaped(text, i, ctx?)`

```ts
function readEscaped(text: string, i: number, ctx?): [string, number]
```

`readEscapedSequence` 的带兜底版本：找到转义就返回字面值，没找到就返回当前字符。**永远有返回值**，适合写扫描循环。

```ts
readEscaped("a\\|b", 0);  // → ["a", 1]
readEscaped("a\\|b", 1);  // → ["|", 3]  — 吃掉 \|，输出 |
readEscaped("a\\|b", 3);  // → ["b", 4]
```

`unescapeInline` 本质上就是循环调 `readEscaped` 拼结果。

---

### `createToken(draft, position?, ctx?)`

```ts
function createToken(draft: TokenDraft, position?: SourceSpan, ctx?: DslContext | CreateId): TextToken
```

从 `TokenDraft` 构建最终的 `TextToken`——分配 ID、附加位置。所有 token 创建最终都经过这个函数。

**ID 解析顺序：**
1. `ctx` 是函数 → 直接当 CreateId 用
2. `ctx` 是 DslContext 且有 `createId` → 用它
3. 模块级 `activeCreateId`（已弃用路径）
4. 兜底：顺序计数器 `rt-0, rt-1, ...`

新代码请传 `DslContext`，别传裸函数。
