# Writing Tag Handlers

[Stable Token IDs](en-Stable-Token-IDs) | [Handler Utilities](en-Handler-Utilities)

Most tags should use [Handler Helpers](en-Handler-Helpers) (`createSimpleInlineHandlers`, `createPipeHandlers`, etc.). Only write a manual `TagHandler` when the helpers cannot express your logic -- for example, when you need conditional output, validation, side effects, or access to the raw arg string in a pipe-aware handler.

---

## `TagHandler` Interface

```ts
interface TagHandler {
  inline?: (tokens: TextToken[], ctx?: DslContext) => TokenDraft;
  raw?: (arg: string | undefined, content: string, ctx?: DslContext) => TokenDraft;
  block?: (arg: string | undefined, content: TextToken[], ctx?: DslContext) => TokenDraft;
}
```

A `TagHandler` is a plain object with up to three optional methods, one for each DSL form. You implement only the forms your tag supports. The parser calls the appropriate method based on which syntactic form the user wrote.

---

### `inline` Handler

```ts
inline?: (tokens: TextToken[], ctx?: DslContext) => TokenDraft;
```

Called when the user writes the inline form: `$$tagName(inline content)$$`.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `tokens` | `TextToken[]` | The recursively parsed child tokens from inside the parentheses. Text leaf tokens still contain escape sequences in their `value` strings -- they have NOT been unescaped yet. Non-text child tokens (from nested tags) are fully formed. |
| `ctx` | `DslContext \| undefined` | The parse context containing `syntax` (the active `SyntaxConfig`) and optionally `createId` (the ID generator). Forward this to any utility function calls (`parsePipeArgs`, `createToken`, etc.) to ensure consistent syntax and ID generation. |

**Returns:** `TokenDraft` -- an object with at least `type` and `value`, plus any extra fields your token needs. The parser will assign an `id` and optional `position` before adding it to the output tree.

**Escape sequence note:** The `tokens` array contains text leaves with raw escape sequences. For example, if the user wrote `$$bold(hello \| world)$$`, the text token's value will be `"hello \\| world"`, not `"hello | world"`. If you need unescaped text, use `materializeTextTokens(tokens, ctx)` or `extractText(tokens)` + `unescapeInline(text, ctx)`. If you use `parsePipeArgs`, its `.text()` and `.materializedTokens()` methods handle unescaping for you.

---

### `raw` Handler

```ts
raw?: (arg: string | undefined, content: string, ctx?: DslContext) => TokenDraft;
```

Called when the user writes the raw form:

```
$$tagName(arg)%
raw content here
%end$$
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `arg` | `string \| undefined` | The text between `(` and `)%`. This is `undefined` when the user writes an empty arg (just `$$tagName()%`). Note: this is NOT pipe-parsed -- it is the raw arg string. Use `parsePipeTextArgs(arg ?? "", ctx)` if you need pipe splitting. |
| `content` | `string` | The raw string between the opening `)%\n` and the closing `\n%end$$`. This is **not parsed** -- it is the literal text as written, including any DSL syntax characters, newlines, and indentation. This is the defining feature of raw handlers: the content is opaque. |
| `ctx` | `DslContext \| undefined` | Parse context. Forward to utility calls. |

**Returns:** `TokenDraft`.

**Use cases for raw handlers:** code blocks, math expressions, embedded JSON/YAML, diagram definitions -- anything where the content should not be recursively parsed as DSL markup.

---

### `block` Handler

```ts
block?: (arg: string | undefined, content: TextToken[], ctx?: DslContext) => TokenDraft;
```

Called when the user writes the block form:

```
$$tagName(arg)*
block content here with $$nested(tags)$$ supported
*end$$
```

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `arg` | `string \| undefined` | The text between `(` and `)*`. This is `undefined` when the user writes an empty arg. Like `raw`, this is the raw arg string; use `parsePipeTextArgs` for pipe splitting. |
| `content` | `TextToken[]` | The recursively parsed tokens from the block body. Unlike `raw`, this content IS parsed -- nested tags, escapes, and all DSL syntax within the block body have been processed. Text leaves still contain escape sequences (same as `inline`). |
| `ctx` | `DslContext \| undefined` | Parse context. |

**Returns:** `TokenDraft`.

---

### Unsupported Forms

You only need to implement the forms your tag supports. If a user writes a form that the handler does not implement, the parser degrades gracefully: the entire markup (including the `$$tagName(...)$$` delimiters) is emitted as plain text. No error is thrown.

For example, if your handler only implements `inline` and the user writes the raw form, the raw syntax is treated as literal text:

```ts
const handlers = {
  bold: {
    inline: (tokens, ctx) => ({ type: "bold", value: materializeTextTokens(tokens, ctx) }),
    // No raw or block -- those forms degrade to plain text
  },
};
```

You can also use `allowForms` in `ParseOptions` to globally restrict which forms the parser will accept.

---

## Complete Example: Helpers + Manual Handler

This example shows the typical pattern of using helpers for most tags and a manual handler for a tag with custom logic:

```ts
import {
  createSimpleInlineHandlers,
  createPipeHandlers,
  parseRichText,
  parsePipeTextArgs,
  materializeTextTokens,
  type TextToken,
  type DslContext,
  type TagHandler,
  type TokenDraft,
} from "yume-dsl-rich-text";

// --- Simple inline wrappers via helper ---
const simple = createSimpleInlineHandlers(["bold", "italic", "underline"]);

// --- Pipe-aware handlers via helper ---
const piped = createPipeHandlers({
  link: {
    inline: (args, ctx) => ({
      type: "link",
      url: args.text(0),
      value: args.materializedTailTokens(1),
    }),
  },
  img: {
    inline: (args) => ({
      type: "image",
      src: args.text(0),
      alt: args.text(1, ""),
      value: "",
    }),
  },
});

// --- Manual handler: code tag with raw form, validation, and pipe arg ---
const manual: Record<string, TagHandler> = {
  code: {
    raw: (arg: string | undefined, content: string, ctx?: DslContext): TokenDraft => {
      // Parse the arg for language hint
      const pipeArgs = parsePipeTextArgs(arg ?? "", ctx);
      const lang = pipeArgs.text(0, "text");
      const label = pipeArgs.text(1, "");

      // Validate: code block must not be empty
      const trimmed = content.trim();
      if (!trimmed) {
        // Returning an empty code token is valid; the consumer decides how to handle it.
        // Alternatively, you could report an error via ctx if you had an onError channel.
      }

      return {
        type: "code",
        lang,
        label,
        value: trimmed,
      };
    },
  },
};

// --- Combine all handlers ---
const handlers = { ...simple, ...piped, ...manual };

const tokens = parseRichText(
  "$$bold(Hello)$$ $$link(https://example.com | click here)$$",
  { handlers },
);
```

---

## `PipeArgs`

`PipeArgs` is the structured view returned by `parsePipeArgs` and `parsePipeTextArgs`. It provides lazy accessors over pipe-delimited segments. See [Handler Utilities](en-Handler-Utilities#parsePipeArgs) for how to obtain one.

```ts
interface PipeArgs {
  parts: TextToken[][];
  has: (index: number) => boolean;
  text: (index: number, fallback?: string) => string;
  materializedTokens: (index: number, fallback?: TextToken[]) => TextToken[];
  materializedTailTokens: (startIndex: number, fallback?: TextToken[]) => TextToken[];
}
```

---

### `parts`

```ts
parts: TextToken[][]
```

The raw token arrays after splitting by the pipe divider. Each element is one segment's tokens. Escape sequences in text leaves are **NOT** yet resolved -- this is the unprocessed split result.

You typically do not access `parts` directly. Use the accessor methods below instead. `parts` is exposed for advanced use cases where you need the raw token structure (e.g., counting segments, iterating with custom logic).

---

### `has(index)`

```ts
has: (index: number) => boolean
```

Returns `true` if a segment exists at the given index. Returns `false` for negative indices and indices beyond the end of the parts array.

```ts
const args = parsePipeArgs(tokens, ctx);
if (args.has(1)) {
  // A second segment was provided
}
```

---

### `text(index, fallback?)`

```ts
text: (index: number, fallback?: string) => string
```

Returns the plain text content of the segment at `index`:
1. Extracts text from the segment's tokens (recursively, via `extractText`)
2. Unescapes DSL escape sequences (via `unescapeInline`)
3. Trims leading and trailing whitespace

If the segment does not exist, returns `fallback` (default: `""`).

```ts
const args = parsePipeArgs(tokens, ctx);
const url = args.text(0);           // First segment as plain string
const title = args.text(1, "");     // Second segment, empty string if missing
const lang = args.text(2, "text");  // Third segment, "text" if missing
```

**Note:** This discards all token structure. If the segment contains nested tags (e.g., `$$bold(label)$$ text`), you get the flattened plain text without any markup. Use `materializedTokens` when you need to preserve structure.

---

### `materializedTokens(index, fallback?)`

```ts
materializedTokens: (index: number, fallback?: TextToken[]) => TextToken[]
```

Returns the tokens of the segment at `index` with escape sequences resolved in text-type leaves. Non-text tokens (from nested tags) are left as-is. This is the method to use when the segment contains rich content you want to render.

If the segment does not exist, returns `fallback` (default: `[]`).

```ts
const args = parsePipeArgs(tokens, ctx);
return {
  type: "link",
  url: args.text(0),                      // URL as plain string
  value: args.materializedTokens(1, []),   // Display text as token tree
};
```

Internally calls `materializeTextTokens(parts[index], ctx)`.

---

### `materializedTailTokens(startIndex, fallback?)`

```ts
materializedTailTokens: (startIndex: number, fallback?: TextToken[]) => TextToken[]
```

Takes all segments from `startIndex` onward, flattens them into a single token array, then materializes (unescapes text leaves). This is useful for patterns where the first argument is a fixed-format value (like a URL) and everything after it is free-form display text that might contain pipes:

```ts
// Input: $$link(https://example.com | Click | here | for details)$$
const args = parsePipeArgs(tokens, ctx);
return {
  type: "link",
  url: args.text(0),                         // "https://example.com"
  value: args.materializedTailTokens(1, []),  // All of "Click | here | for details" as tokens
};
```

If `startIndex` is negative or beyond the parts array, returns `fallback` (default: `[]`).

**Why flatten?** Without `materializedTailTokens`, you would need to manually iterate `parts.slice(startIndex)`, flatten, and materialize. This method encapsulates that pattern.

---

## `parsePipeTextList`

```ts
function parsePipeTextList(text: string, ctx?: DslContext): string[]
```

A convenience function for splitting a plain-text pipe-delimited string into an array of trimmed strings. No token trees are involved -- this is purely string-level.

**Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `text` | `string` | The pipe-delimited string to split. |
| `ctx` | `DslContext \| undefined` | Optional context for syntax resolution (determines the pipe character). |

**Returns:** `string[]` -- one entry per pipe-separated segment, trimmed.

**Example:**

```ts
import { parsePipeTextList } from "yume-dsl-rich-text";

parsePipeTextList("ts | Demo | Label");
// → ["ts", "Demo", "Label"]

parsePipeTextList("single");
// → ["single"]

parsePipeTextList("");
// → [""]
```

**Internally:** Wraps `text` in a text token, calls `parsePipeTextArgs`, then maps each part to its `.text()` representation. This means escape sequences are properly handled -- `"a \\| b"` produces `["a | b"]`, not `["a ", " b"]`.

**Use in manual handlers:** This is the go-to for raw and block handlers where the `arg` parameter is a string and you need it split by pipes:

```ts
const handlers = {
  code: {
    raw: (arg, content, ctx) => {
      const parts = parsePipeTextList(arg ?? "", ctx);
      const lang = parts[0] || "text";
      const filename = parts[1] || "";
      return { type: "code", lang, filename, value: content };
    },
  },
};
```
