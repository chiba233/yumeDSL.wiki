# 稳定 Token ID

[Token 结构](zh-CN-Token-结构) | [编写标签处理器](zh-CN-编写标签处理器)

Token ID 用于标识解析后 token 树中的每个节点。它们被用作 React/Vue 的 key、动画目标、diff 锚点，以及任何需要在重新渲染或重新解析时引用特定 token 的场景。yume-dsl-rich-text 提供了两种策略：默认的顺序计数器，以及通过 `createEasyStableId` 实现的基于内容的稳定 ID。

---

## 默认顺序 ID

默认情况下，每次 `parseRichText` 调用都会按简单的顺序模式分配 ID：

```
rt-0, rt-1, rt-2, rt-3, ...
```

计数器在每次 `parseRichText` 调用开始时重置。这意味着：

- **单次调用内确定性：** 相同的输入总是产生相同的 ID。
- **跨编辑时不稳定：** 在源文本前面插入一个 token 会导致后续所有 ID 偏移。如果之前 `rt-3` 指向一个 bold token，在它前面添加一个新 token 会使其变为 `rt-4`。

```ts
import { parseRichText } from "yume-dsl-rich-text";

// First parse
const tokens1 = parseRichText("Hello $$bold(world)$$", { handlers });
// tokens1[0].id === "rt-0"  (text: "Hello ")
// tokens1[1].id === "rt-1"  (bold: "world")

// Insert new content before "Hello"
const tokens2 = parseRichText("Prefix $$italic(new)$$ Hello $$bold(world)$$", { handlers });
// tokens2[0].id === "rt-0"  (text: "Prefix ")
// tokens2[1].id === "rt-1"  (italic: "new")  <-- was bold's ID!
// tokens2[2].id === "rt-2"  (text: " Hello ")
// tokens2[3].id === "rt-3"  (bold: "world")  <-- shifted from rt-1
```

对于静态内容或一次性渲染，顺序 ID 完全够用。对于 ID 稳定性重要的场景（动画、带 key 的列表、持久化），请使用 `createEasyStableId`。

---

## `createEasyStableId(options?)`

```ts
function createEasyStableId(options?: EasyStableIdOptions): CreateId
```

返回一个**解析会话级别的有状态** `CreateId` 生成器，使用 FNV-1a 32 位哈希生成基于内容的 ID。ID 不依赖于流中的位置，而是根据 token 的_内容_推导。

### 内部工作原理

生成器对每个 token 执行五步流程：

1. **计算指纹**。默认指纹递归地序列化 `type` + `value`。对于字符串值的 token，产生 `type:value`。对于包含嵌套子节点的 token，产生 `type:[child1,child2,...]`，其中每个子节点以相同方式计算指纹。如果提供了自定义 `fingerprint` 函数，则调用该函数。

2. **使用 FNV-1a 32 位哈希**对指纹进行哈希。这是一种快速的非加密哈希，具有良好的分布性。使用默认指纹时，哈希是增量计算的（将字符直接送入 FNV 状态），不会构建中间字符串，以提高性能。

3. **格式化 ID** 为 `{prefix}-{hash_base36}`。哈希值转换为 base-36（数字 + 小写字母）以实现紧凑表示。使用默认前缀 `"s"` 时，典型 ID 看起来像 `s-1a2b3c4`。

4. **跟踪已见哈希**，使用内部 `Map<string, number>`。该 map 记录在此生成器的生命周期内，每个格式化的 key 被产生了多少次。

5. **消除歧义。** 某个 key 的首次出现直接使用。第二次加上 `-1` 后缀，第三次加上 `-2`，依此类推：
   - 第一个：`s-abc`
   - 第二个：`s-abc-1`
   - 第三个：`s-abc-2`

### `EasyStableIdOptions`

```ts
interface EasyStableIdOptions {
  /** Prefix prepended to every generated ID. Default: "s". */
  prefix?: string;

  /**
   * Custom fingerprint function.
   * Receives the TokenDraft and returns a string used as hash input.
   * Default: type + value (recursive for nested tokens).
   */
  fingerprint?: (token: TokenDraft) => string;
}
```

---

### `prefix`

添加到每个生成 ID 前面的字符串，以短横线分隔。默认值为 `"s"`。

当你有多个独立的文档上下文，其 token 可能出现在同一个 DOM 或数据存储中，并且你希望避免任何歧义时，可以修改此选项：

```ts
// Document A tokens: "doc-a-1a2b3c4", "doc-a-5e6f7g8", ...
const createIdA = createEasyStableId({ prefix: "doc-a" });

// Document B tokens: "doc-b-9h0i1j2", ...
const createIdB = createEasyStableId({ prefix: "doc-b" });
```

前缀对哈希计算来说纯粹是装饰性的——它不影响哈希值本身，只影响最终格式化的字符串。

---

### `fingerprint`

自定义函数，控制哪些内容被送入哈希。它接收一个 `TokenDraft`，必须返回一个字符串。该字符串随后使用 FNV-1a 32 位哈希来生成 ID。

默认指纹使用 `type` + `value`，对嵌套的 `TextToken[]` 值进行递归。这意味着具有相同 type 和内容的两个 token 总是产生相同的基础哈希。

**重要：** `TokenDraft` 具有索引签名（`[key: string]: unknown`），因此 handler 附加的字段如 `lang`、`href` 或 `level` 是可访问的，但类型为 `unknown`。使用前必须进行类型收窄。

#### 自定义指纹示例：包含 `lang`

如果你的 code handler 附加了 `lang` 字段，两个语言不同但内容相同的代码块在默认指纹下会发生碰撞。包含 `lang` 可以区分它们：

```ts
const createId = createEasyStableId({
  fingerprint: (t) => {
    const lang = typeof t.lang === "string" ? t.lang : "";
    const value = typeof t.value === "string" ? t.value : "";
    return `${t.type}:${lang}:${value}`;
  },
});

const tokens = parseRichText(input, { handlers, createId });
// A code block with lang="ts" and a code block with lang="py"
// now get different IDs even if the code content is identical.
```

#### 自定义指纹示例：忽略值

如果你希望 ID 仅基于类型及其在同类型中的位置（适用于内容预期会变化但结构不变的场景）：

```ts
const createId = createEasyStableId({
  fingerprint: (t) => t.type,
});
// All "bold" tokens share the base hash, disambiguated by order: s-xyz, s-xyz-1, s-xyz-2
// All "link" tokens share a different base hash: s-abc, s-abc-1
```

---

### 稳定性保证

理解什么是稳定的、什么不是，对于选择此策略至关重要：

| 场景 | 稳定？ | 说明 |
|---|---|---|
| 编辑其他 token 的内容 | 是 | 每个 token 的哈希是独立的；改变一个对其他无影响。 |
| 在末尾追加新 token | 是 | 现有 token 保持其 ID。新 token 获得新哈希。 |
| 在现有 token 前插入具有**唯一**指纹的 token | 是 | 新 token 获得自己的哈希。现有 token 不受影响。 |
| 在现有重复 token 前插入具有**重复**指纹的 token | **部分** | 新 token 获得无后缀的 ID。之前无后缀的 token 变为 `-1`，之前的 `-1` 变为 `-2`，依此类推。 |
| 删除具有重复项的 token | **部分** | 剩余重复项的后缀编号可能会偏移。 |
| 更改 token 的内容（其指纹改变） | 被更改的 token 获得新 ID。所有其他 token 不受影响。 |

**关于哈希碰撞：** FNV-1a 32 位有 2^32 种可能的输出。对于典型的文档大小（数百到数千个 token），碰撞极不可能发生。然而，理论上是可能的——两个指纹完全不同的 token 可能产生相同的哈希。消歧计数器仍然保证 ID 唯一，但这些 token 会共享一个基础 key。这对于 UI key（React key、Vue `:key`、动画目标）是完全可接受的。**不要将这些 ID 用作数据库主键**，因为那里需要全局唯一性。

---

### 基本用法示例

```ts
import { createEasyStableId, parseRichText } from "yume-dsl-rich-text";

const handlers = {
  ...createSimpleInlineHandlers(["bold", "italic"]),
};

const tokens = parseRichText("Hello $$bold(world)$$", {
  handlers,
  createId: createEasyStableId(),
});

// tokens[0].id === "s-xxxxxxx"   (text: "Hello ")
// tokens[1].id === "s-yyyyyyy"   (bold: "world")
// Editing "Hello" to "Hi" does NOT change the bold token's ID.
```

---

### 消歧示例

当两个 token 产生相同的指纹（因此产生相同的哈希）时，消歧会自动生效：

```ts
const tokens = parseRichText("$$bold(hi)$$ and $$bold(hi)$$", {
  handlers,
  createId: createEasyStableId(),
});

// Both bold tokens have type="bold" and value containing "hi"
// They produce the same fingerprint and the same hash.
//
// tokens[0].id === "s-x1y2z3"     (text: " and " gets a different hash)
// tokens[1].id === "s-a1b2c3"     (first bold: "hi") -- unsuffixed
// tokens[2].id === "s-a1b2c3-1"   (second bold: "hi") -- disambiguated
//
// Note: the text token between them has a completely different hash,
// so it does not interfere with the bold disambiguation counter.
```

如果添加第三个相同的 `$$bold(hi)$$`，它将获得 `s-a1b2c3-2`。

---

### 作用域

生成器是**有状态的**——用于消歧的 `Map` 存在于 `createEasyStableId()` 返回的闭包内。生成器的使用方式决定了唯一性的作用域。

#### 每次解析作用域（推荐）

每次解析调用获得一个新的生成器。ID 在不同文档之间是独立的。消歧计数器在每次解析时重置。

```ts
import { parseRichText, createEasyStableId } from "yume-dsl-rich-text";

// Each call to parseRichText gets its own generator:
const tokensA = parseRichText(textA, {
  handlers,
  createId: createEasyStableId(),
});

const tokensB = parseRichText(textB, {
  handlers,
  createId: createEasyStableId(),
});

// tokensA and tokensB may contain overlapping IDs -- that is fine
// because they belong to independent documents.
```

这是大多数用例的推荐方式。它使每个文档保持自包含。

#### 共享作用域

单个生成器在多次解析调用中复用。消歧计数器会延续，因此该生成器生命周期内所有解析的 ID 都是全局唯一的。

```ts
import { createParser, createEasyStableId } from "yume-dsl-rich-text";

const stableId = createEasyStableId({ prefix: "doc" });
const dsl = createParser({ handlers, createId: stableId });

dsl.parse(text1); // counter starts at 0
dsl.parse(text2); // counter continues from where text1 left off
```

当多次解析的 token 共存于同一个集合中时使用共享作用域（例如，多文档编辑器中所有 token 在单个树中渲染）。

**注意：** 使用共享作用域时，重新解析较早的文档而不重新解析后面的文档，会导致后面文档的消歧后缀发生偏移。如果你需要完全独立的重新解析，请使用每次解析作用域。

---

### 与 `createParser` 集成

使用工厂 API 时，你可以在工厂级别传入 `createId`，也可以在每次解析时覆盖它：

```ts
import { createParser, createEasyStableId } from "yume-dsl-rich-text";

// Factory-level default (shared scope):
const dsl = createParser({
  handlers,
  createId: createEasyStableId({ prefix: "app" }),
});

// Per-parse override (independent scope):
const tokens = dsl.parse(text, {
  createId: createEasyStableId({ prefix: "page" }),
});
```

每次解析的 `createId` 优先于工厂级别的。

---

### 何时使用哪种策略

| 策略 | 最适合 |
|---|---|
| 默认顺序 (`rt-N`) | 静态内容、一次性渲染、测试、快速原型 |
| `createEasyStableId()` 每次解析 | React/Vue 带 key 列表、动画、任何 token 编辑后重新渲染的 UI |
| `createEasyStableId()` 共享 | 多文档编辑器、合并多次解析结果的 token 存储 |
| 自定义 `CreateId` 函数 | 数据库支持的 ID、UUID 或内置选项未涵盖的任何方案 |
