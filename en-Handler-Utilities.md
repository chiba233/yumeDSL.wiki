# Handler Utilities

[Writing Tag Handlers](en-Writing-Tag-Handlers) | [Token Structure](en-Token-Structure)

This page documents **all** handler utility functions in detail. In the README, these are split into "everyday" and "advanced" categories -- here every function gets full coverage with parameters, return values, internal behavior, and edge cases.

All functions listed here are public exports of `yume-dsl-rich-text`.

---

## Everyday Utilities

These are the functions you will reach for most often when writing tag handlers.

---

### `parsePipeArgs(tokens, ctx?)`

```ts
function parsePipeArgs(tokens: TextToken[], ctx?: DslContext): PipeArgs
```

Split inline tokens by the pipe divider and return a `PipeArgs` view with lazy accessors for text extraction, materialization, and tail collection.

**How it works internally:**

1. Calls `splitTokensByPipe(tokens, ctx)` to split the tokens into segments by the `tagDivider` character (default `|`).
2. Wraps the resulting `TextToken[][]` in a `PipeArgs` object whose accessor methods (`text`, `materializedTokens`, `materializedTailTokens`) are evaluated lazily on each call.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `tokens` | `TextToken[]` | The inline content tokens from the parser. These are the raw tokens as received by an `inline` handler -- text leaves still contain escape sequences. |
| `ctx` | `DslContext \| undefined` | Optional parse context. When provided, syntax resolution uses `ctx.syntax` instead of the module default. Forward the `ctx` parameter from your handler. |

**Returns:** A `PipeArgs` object. See [Writing Tag Handlers](en-Writing-Tag-Handlers#PipeArgs) for the full interface documentation.

**Example:**

```ts
import { parsePipeArgs, type TagHandler } from "yume-dsl-rich-text";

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

**Edge cases:**

- If `tokens` is empty, returns a `PipeArgs` with one empty segment: `parts` is `[[]]`, `has(0)` is `true`, `text(0)` is `""`.
- If there are no pipe dividers, the entire token array is a single segment.
- Escaped dividers (`\|`) are NOT treated as split points -- they remain as escaped text in the current segment.

---

### `parsePipeTextArgs(text, ctx?)`

```ts
function parsePipeTextArgs(text: string, ctx?: DslContext): PipeArgs
```

Like `parsePipeArgs` but accepts a plain string instead of tokens. Useful in `raw` and `block` handlers where the `arg` parameter is a string.

**How it works internally:**

1. Wraps `text` in a single text token via `createTextToken(text, ctx)`.
2. Calls `parsePipeArgs([textToken], ctx)` and returns the result.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `text` | `string` | The pipe-delimited string to parse. Typically the `arg` parameter from a `raw` or `block` handler. Pass `arg ?? ""` to handle the `undefined` case. |
| `ctx` | `DslContext \| undefined` | Optional parse context for syntax and ID resolution. |

**Returns:** A `PipeArgs` object, identical in shape to what `parsePipeArgs` returns.

**Example:**

```ts
const codeHandler: TagHandler = {
  raw: (arg, content, ctx) => {
    const args = parsePipeTextArgs(arg ?? "", ctx);
    return {
      type: "code",
      lang: args.text(0, "text"),
      filename: args.text(1, ""),
      value: content,
    };
  },
};
```

**Edge cases:**

- Empty string input: returns a `PipeArgs` with one segment whose `text(0)` is `""`.
- Escape sequences in the string are handled correctly by the underlying `splitTokensByPipe`.

---

### `parsePipeTextList(text, ctx?)`

```ts
function parsePipeTextList(text: string, ctx?: DslContext): string[]
```

Shorthand for splitting a pipe-delimited string into an array of trimmed strings. No token trees involved -- returns plain strings only.

**How it works internally:**

1. Calls `parsePipeTextArgs(text, ctx)` to get a `PipeArgs` object.
2. Maps each part index to `parsed.text(i)`, producing a trimmed, unescaped string for each segment.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `text` | `string` | The pipe-delimited string to split. |
| `ctx` | `DslContext \| undefined` | Optional parse context. |

**Returns:** `string[]` -- one trimmed string per pipe-separated segment.

**Example:**

```ts
import { parsePipeTextList } from "yume-dsl-rich-text";

parsePipeTextList("ts | Demo | Label");
// → ["ts", "Demo", "Label"]

parsePipeTextList("  hello  ");
// → ["hello"]

parsePipeTextList("a \\| b | c");
// → ["a | b", "c"]  — escaped pipe is not a split point
```

---

### `extractText(tokens?)`

```ts
function extractText(tokens?: TextToken[]): string
```

Recursively extract plain text from a token tree. Concatenates all text content without any unescaping or structure preservation.

**How it works internally:**

For each token in the array:
- If `value` is a `string`, append it to the result.
- If `value` is a `TextToken[]`, recurse into the children.

This produces a flat string of all text content in document order.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `tokens` | `TextToken[] \| undefined` | The token tree to extract text from. |

**Returns:** `string` -- the concatenated plain text. Returns `""` if `tokens` is `undefined`, `null`, or an empty array.

**Example:**

```ts
import { extractText } from "yume-dsl-rich-text";

const tokens = parseRichText("Hello $$bold(world)$$", { handlers });
extractText(tokens);
// → "Hello world"
// Note: "Hello " comes from a text token, "world" comes from
// the bold token's nested text child.
```

**Important:** `extractText` does **not** unescape. If a text token contains `"hello \\| world"`, the output includes the backslash: `"hello \\| world"`. To get unescaped text, use `unescapeInline(extractText(tokens), ctx)` or use `PipeArgs.text()` which does both.

**Important:** `extractText` does **not** preserve structure. A bold token wrapping "hello" and a plain text token "hello" both contribute the same string. This function is for extracting searchable/display text, not for serialization.

---

### `createTextToken(value, ctx?)`

```ts
function createTextToken(value: string, ctx?: DslContext): TextToken
```

Create a minimal text token with type `"text"`, the given string value, and an auto-generated ID.

**How it works internally:**

Calls `createToken({ type: "text", value }, undefined, ctx)`. The ID is resolved through the standard `createToken` ID resolution chain (see [](#createToken) below).

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `value` | `string` | The text content for the token. |
| `ctx` | `DslContext \| undefined` | Optional context for ID generation. |

**Returns:** `TextToken` -- `{ type: "text", value, id }`.

**Example:**

```ts
import { createTextToken } from "yume-dsl-rich-text";

const token = createTextToken("hello");
// { type: "text", value: "hello", id: "rt-0" }
```

**Use case:** When building token arrays manually inside a handler. For example, inserting separator tokens between segments:

```ts
const separator = createTextToken(" | ", ctx);
```

---

## Advanced Utilities

These functions are the building blocks underneath the everyday utilities. Use them when you need lower-level control.

---

### `splitTokensByPipe(tokens, ctx?)`

```ts
function splitTokensByPipe(tokens: TextToken[], ctx?: DslContext): TextToken[][]
```

The raw pipe-splitting function without the `PipeArgs` wrapper. Returns an array of token arrays, one per segment.

**How it works internally:**

Iterates through the input tokens:

1. **Non-text tokens** (or tokens with `TextToken[]` value) are appended to the current segment as-is. They are never split.

2. **Text tokens** (type `"text"` with string value) are scanned character by character:
   - If an escape sequence is found (via `readEscapedSequence`), the escaped form (including the escape character) is kept in the current buffer. The divider within an escape is NOT treated as a split point.
   - If the `tagDivider` is found at the current position, the accumulated buffer is flushed as a text token into the current segment, a new segment is started, and whitespace immediately after the divider is consumed (trimmed from the start of the next segment).
   - Otherwise, the character is appended to the buffer.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `tokens` | `TextToken[]` | Input token array to split. |
| `ctx` | `DslContext \| undefined` | Optional context for syntax resolution. |

**Returns:** `TextToken[][]` -- array of segments. Always has at least one element (even for empty input).

**Behavior details:**

- Escaped dividers (`\|` with default syntax) are kept as escaped text, not split, and not unescaped. The text `"a \\| b"` stays as one segment with value `"a \\| b"`.
- Whitespace after a divider is consumed. `"a | b"` produces segments `["a "]` and `["b"]`, not `["a "]` and `[" b"]`.
- Empty segments are possible. `"a || b"` produces three segments: `["a "]`, `[]`, `["b"]`.
- Non-text tokens with string values (e.g., a raw-code token) are NOT scanned for dividers. Only tokens with `type === "text"` are candidates for splitting.

**When to use:** Only when you need the raw segments without `PipeArgs` convenience methods. In most cases, `parsePipeArgs` is the better choice.

---

### `materializeTextTokens(tokens, ctx?)`

```ts
function materializeTextTokens(tokens: TextToken[], ctx?: DslContext): TextToken[]
```

Recursively unescape DSL escape sequences in text-type leaf tokens. This is the "materialization" step that resolves `\\|` to `|`, `\\)$$` to `)$$`, and so on.

**Key behavior:**

| Token type | `value` type | Action |
|---|---|---|
| `"text"` | `string` | Unescape via `unescapeInline` -- returns new token with resolved value |
| `"text"` | `TextToken[]` | Recurse into children |
| Any other type | `string` | **Left untouched** -- non-text tokens with string values (e.g., raw-code content) are preserved as-is |
| Any other type | `TextToken[]` | Recurse into children |

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `tokens` | `TextToken[]` | The token array to materialize. |
| `ctx` | `DslContext \| undefined` | Optional context for syntax resolution. |

**Returns:** `TextToken[]` -- a new array with text leaves unescaped. Does **not** mutate the input array.

**Example:**

```ts
import { materializeTextTokens } from "yume-dsl-rich-text";

// Suppose tokens contain a text leaf with value "hello \\) world"
const materialized = materializeTextTokens(tokens, ctx);
// The text leaf now has value "hello ) world"
```

**Why "materialize"?** During parsing, text tokens retain their escape sequences so that pipe splitting and other processing can distinguish escaped dividers from real ones. Materialization is the final step that resolves escapes into their literal values. This is done lazily -- only when the consumer actually needs the final text.

**Why non-text tokens are skipped:** A raw-code token might contain `"console.log(\\n)"` where the backslash-n is literal JavaScript, not a DSL escape. Materializing it would corrupt the content. By only processing `type === "text"` tokens, the function avoids this.

---

### `unescapeInline(str, ctx?)`

```ts
function unescapeInline(str: string, ctx?: DslContext | SyntaxConfig): string
```

Unescape all DSL escape sequences in a string. Performs a left-to-right scan, calling `readEscaped` at each position to consume one "output unit" at a time.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `str` | `string` | The string containing DSL escape sequences to resolve. |
| `ctx` | `DslContext \| SyntaxConfig \| undefined` | Context for syntax resolution. Accepts a full `DslContext`, a bare `SyntaxConfig`, or nothing (falls back to module default). |

**Returns:** `string` -- the input with all valid escape sequences replaced by their literal values.

**Example:**

```ts
import { unescapeInline } from "yume-dsl-rich-text";

unescapeInline("hello \\) world");
// → "hello ) world"

unescapeInline("a \\| b \\| c");
// → "a | b | c"

unescapeInline("no escapes here");
// → "no escapes here"

// Backslash followed by non-escapable character: kept as-is
unescapeInline("path\\to\\file");
// → "path\\to\\file"  (assuming "t" and "f" are not escapable tokens)
```

**Escapable tokens** (with default syntax): `)$$`, `)%`, `)*`, `%end$$`, `*end$$`, `(`, `)`, `|`, `\`. These are derived from the `SyntaxConfig` and sorted by length descending for longest-match-first behavior.

**Edge case:** A lone escape character (`\`) at the end of the string, or followed by a non-escapable character, is output literally. It is not an error.

---

### `readEscapedSequence(text, i, ctx?)`

```ts
function readEscapedSequence(
  text: string,
  i: number,
  ctx?: DslContext | SyntaxConfig,
): [string | null, number]
```

Character-level escape scanner. Checks if position `i` in `text` is the start of a valid DSL escape sequence.

**How it works:**

1. Check if `text` starts with `escapeChar` (default `\`) at position `i`.
2. If no: return `[null, i]` -- not an escape, position unchanged.
3. If yes: check each `escapableToken` (sorted by length descending for longest-match-first) starting at position `i + escapeChar.length`.
4. If a token matches: return `[matchedToken, positionAfterToken]`.
5. If escape char is present but no valid token follows: return `[null, i]` -- the backslash is not consumed.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `text` | `string` | The full text being scanned. |
| `i` | `number` | The position to check. |
| `ctx` | `DslContext \| SyntaxConfig \| undefined` | Context for syntax resolution. |

**Returns:** A tuple:

| Return | Meaning |
|---|---|
| `[escapedToken, nextIndex]` | Escape found. `escapedToken` is the literal string that was escaped (e.g., `"\|"` produces `"\|"` as the token -- the pipe character). `nextIndex` is the position after the entire escape sequence. |
| `[null, i]` | Not an escape at this position. The index `i` is returned unchanged -- the caller must advance the position itself. |

**Example:**

```ts
import { readEscapedSequence } from "yume-dsl-rich-text";

const text = "hello \\| world";
//            0123456789...

readEscapedSequence(text, 6);
// → ["|", 8]  — found escape for "|", next position is 8

readEscapedSequence(text, 0);
// → [null, 0]  — "h" is not an escape char
```

**`escapableTokens`** include (with default syntax): `)$$`, `)%`, `)*`, `%end$$`, `*end$$`, `(`, `)`, `|`, `\`. These are sorted by length descending so that `%end$$` is checked before `%`, `)*` before `)`, etc.

---

### `readEscaped(text, i, ctx?)`

```ts
function readEscaped(
  text: string,
  i: number,
  ctx?: DslContext | SyntaxConfig,
): [string, number]
```

Read one "output unit" at position `i`. This is the fallback-capable version of `readEscapedSequence`:

- If a valid escape sequence is found: return the unescaped literal value and the position after it.
- If not: return the single character at position `i` and `i + 1`.

**Always returns a value** (unlike `readEscapedSequence` which can return `null`). This makes it the ideal building block for scan loops.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `text` | `string` | The full text being scanned. |
| `i` | `number` | The position to read from. |
| `ctx` | `DslContext \| SyntaxConfig \| undefined` | Context for syntax resolution. |

**Returns:** `[outputString, nextIndex]` -- always valid. `outputString` is either the unescaped literal (for escape sequences) or the raw character at position `i` (for non-escapes).

**Example:**

```ts
import { readEscaped } from "yume-dsl-rich-text";

const text = "a\\|b";

readEscaped(text, 0); // → ["a", 1]
readEscaped(text, 1); // → ["|", 3]  — consumed "\|", output "|"
readEscaped(text, 3); // → ["b", 4]
```

**Relationship to `unescapeInline`:** `unescapeInline` is essentially a loop that calls `readEscaped` repeatedly until the end of the string, concatenating the output strings.

---

### `createToken(draft, position?, ctx?)`

```ts
function createToken(
  draft: TokenDraft,
  position?: SourceSpan,
  ctx?: DslContext | CreateId,
): TextToken
```

Build a `TextToken` from a `TokenDraft` by assigning an `id` (and optionally a `position`). This is the low-level function that all token creation eventually flows through.

**ID resolution order:**

The function resolves the ID generator through the following chain, using the first one found:

1. If `ctx` is a **function** (i.e., a bare `CreateId`): use it directly. This form exists for internal context threading.
2. If `ctx` is a **`DslContext`** with a `createId` property: use `ctx.createId`.
3. Fall back to the **module-level `activeCreateId`** (set by the deprecated `withCreateId` wrapper during a parse run).
4. Fall back to the **sequential counter**: `rt-{N}` where N increments from 0.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `draft` | `TokenDraft` | The token shape to finalize. Must have `type` and `value`. May include any additional fields (they are spread into the result via `{ ...draft, id }`). |
| `position` | `SourceSpan \| undefined` | Optional source position. When provided, it is attached as `result.position`. Only present when `trackPositions: true` is set in parse options. |
| `ctx` | `DslContext \| CreateId \| undefined` | Context for ID resolution. New code should pass `DslContext`. Bare `CreateId` is accepted for internal use. |

**Returns:** `TextToken` -- the finalized token with `id` assigned and optional `position` attached.

**Example:**

```ts
import { createToken } from "yume-dsl-rich-text";

const token = createToken(
  { type: "bold", value: "hello" },
  undefined,
  ctx,
);
// { type: "bold", value: "hello", id: "rt-0" }  (or stable ID if ctx.createId is set)
```

**Extra fields on draft:** Because `TokenDraft` has an index signature, any extra fields you attach are spread into the result:

```ts
const token = createToken(
  { type: "link", value: "click", href: "https://example.com" },
  undefined,
  ctx,
);
// { type: "link", value: "click", href: "https://example.com", id: "..." }
```

**Note for new code:** Always pass `DslContext` rather than a bare `CreateId` function. The bare function form and the module-level `activeCreateId` fallback are deprecated patterns that will be removed in a future major version.
