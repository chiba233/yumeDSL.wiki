# Handler Helpers

[Custom Tag Name Characters](en-Custom-Tag-Name-Characters) | [ParseOptions](en-ParseOptions)

Handler helpers let you register tags in bulk without writing repetitive handler objects.

---

## `createPipeHandlers(definitions)`

```ts
function createPipeHandlers<const T extends Record<string, PipeHandlerDefinition>>(
    definitions: T
): { [K in keyof T]: TagHandler }
```

The recommended handler helper for tags needing pipe parameters, multiple forms, or custom logic. Each handler callback receives pre-parsed `PipeArgs`, so you never call `parsePipeArgs` yourself.

### `PipeHandlerDefinition` interface

```ts
interface PipeHandlerDefinition {
    inline?: (args: PipeArgs, ctx?: DslContext) => TokenDraft;
    raw?: (args: PipeArgs, content: string, ctx?: DslContext, rawArg?: string) => TokenDraft;
    block?: (args: PipeArgs, content: TextToken[], ctx?: DslContext, rawArg?: string) => TokenDraft;
}
```

Each form's callback signature works as follows:

#### `inline` callback

```ts
(args: PipeArgs, ctx?: DslContext) => TokenDraft
```

- **`args`** — a `PipeArgs` object pre-parsed from the inline child tokens via `parsePipeArgs(tokens, ctx)`. The parser splits the inline content by the pipe divider and provides accessor methods (`text()`, `materializedTokens()`, etc.) on the result. See `PipeArgs` below.
- **`ctx`** — optional `DslContext` providing the active syntax config and `createId` factory.
- **No `rawArg`** — inline form does not have a separate arg string. All content lives in the inline child tokens.

#### `raw` callback

```ts
(args: PipeArgs, content: string, ctx?: DslContext, rawArg?: string) => TokenDraft
```

- **`args`** — a `PipeArgs` object pre-parsed from the arg string (the text between the tag prefix and the raw-open delimiter) via `parsePipeTextArgs(arg ?? "", ctx)`. This wraps the plain arg string into a text token and splits by pipe.
- **`content`** — the raw body string between the raw-open and raw-close delimiters. Not recursively parsed; preserved exactly as written (after line-break normalization for multiline tags).
- **`ctx`** — optional `DslContext`.
- **`rawArg`** — the original arg string before pipe parsing. Useful when you need the unparsed arg (e.g. to pass it through to the output token).

#### `block` callback

```ts
(args: PipeArgs, content: TextToken[], ctx?: DslContext, rawArg?: string) => TokenDraft
```

- **`args`** — a `PipeArgs` object pre-parsed from the arg string via `parsePipeTextArgs(arg ?? "", ctx)`, same as raw form.
- **`content`** — an array of `TextToken[]` produced by recursively parsing the block body. All nested tags inside the block are fully resolved.
- **`ctx`** — optional `DslContext`.
- **`rawArg`** — the original arg string before pipe parsing.

### `PipeArgs` interface

```ts
interface PipeArgs {
    parts: TextToken[][];
    has: (index: number) => boolean;
    text: (index: number, fallback?: string) => string;
    materializedTokens: (index: number, fallback?: TextToken[]) => TextToken[];
    materializedTailTokens: (startIndex: number, fallback?: TextToken[]) => TextToken[];
}
```

| Method | Returns | Description |
|---|---|---|
| `parts` | `TextToken[][]` | Raw token segments split by pipe divider. |
| `has(i)` | `boolean` | `true` if segment `i` exists. |
| `text(i, fallback?)` | `string` | Segment `i` extracted as plain text, unescaped and trimmed. Returns `fallback` (default `""`) if missing. |
| `materializedTokens(i, fallback?)` | `TextToken[]` | Segment `i` with text leaves unescaped but token structure preserved. Returns `fallback` (default `[]`) if missing. |
| `materializedTailTokens(start, fallback?)` | `TextToken[]` | All segments from `start` onward flattened into a single array, then materialized. Useful for "label" content that may itself contain pipes. |

### Full example

```ts
import {
    createPipeHandlers,
    type PipeArgs,
    type TextToken,
    type TokenDraft,
} from "yume-dsl-rich-text";

const handlers = createPipeHandlers({
    // Inline-only: $$link(https://example.com | click here)$$
    link: {
        inline(args: PipeArgs): TokenDraft {
            return {
                type: "link",
                url: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
    },

    // Inline + block: $$info(tip)$$ or $$info(tip)*\ncontent\n*end$$
    info: {
        inline(args: PipeArgs): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
        block(args: PipeArgs, content: TextToken[]): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: content,
            };
        },
    },

    // Raw-only: $$code(ts)%\nconst x = 1;\n%end$$
    code: {
        raw(args: PipeArgs, content: string): TokenDraft {
            return {
                type: "code",
                lang: args.text(0, "text"),
                value: content,
            };
        },
    },
});
```

### When to use which helper

| Helper | Pipe-aware? | Inline | Raw | Block | Best for |
|---|---|---|---|---|---|
| **`createPipeHandlers`** | Yes | Yes | Yes | Yes | Most tags — one definition covers any combination of forms |
| `createSimpleInlineHandlers` | No | Yes | — | — | Bulk-registering trivial inline wrappers |
| `createSimpleBlockHandlers` | No | — | — | Yes | Bulk-registering trivial block wrappers |
| `createSimpleRawHandlers` | No | — | Yes | — | Bulk-registering trivial raw wrappers |
| `declareMultilineTags` | — | — | — | — | Declaring line-break normalization only (does not create handlers) |

---

## `createSimpleInlineHandlers(names)`

```ts
function createSimpleInlineHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

Creates inline-only handlers. Each handler materializes child tokens via `materializeTextTokens` (recursively unescapes DSL escape sequences in text-type leaf tokens) and wraps them in a typed token.

**Output token shape:**

```ts
{ type: tagName, value: materializedTokens }
```

Where `materializedTokens` is a `TextToken[]` with all text leaves unescaped.

The `const` generic preserves literal key types so the returned record has exact string-literal keys (e.g., `Record<"bold" | "italic", TagHandler>`) instead of `Record<string, TagHandler>`.

```ts
import { createSimpleInlineHandlers } from "yume-dsl-rich-text";

const handlers = createSimpleInlineHandlers(["bold", "italic", "underline"]);
// Type: Record<"bold" | "italic" | "underline", TagHandler>

// Equivalent to:
// {
//   bold:      { inline: (tokens, ctx) => ({ type: "bold", value: materializeTextTokens(tokens, ctx) }) },
//   italic:    { inline: (tokens, ctx) => ({ type: "italic", value: materializeTextTokens(tokens, ctx) }) },
//   underline: { inline: (tokens, ctx) => ({ type: "underline", value: materializeTextTokens(tokens, ctx) }) },
// }
```

---

## `createSimpleBlockHandlers(names)`

```ts
function createSimpleBlockHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

Creates block-only handlers. Each handler passes through the arg and recursively-parsed content directly.

**Output token shape:**

```ts
{ type: tagName, arg, value: content }
```

- `arg` is `string | undefined` — the text between the tag name and the block-open delimiter. `undefined` when no arg was provided.
- `content` is `TextToken[]` — the recursively-parsed block body.

```ts
import { createSimpleBlockHandlers } from "yume-dsl-rich-text";

const handlers = createSimpleBlockHandlers(["info", "warning", "collapse"]);
// Type: Record<"info" | "warning" | "collapse", TagHandler>
```

---

## `createSimpleRawHandlers(names)`

```ts
function createSimpleRawHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

Creates raw-only handlers. Similar to `createSimpleBlockHandlers` but content is a `string` (not recursively parsed).

**Output token shape:**

```ts
{ type: tagName, arg, value: content }
```

- `arg` is `string | undefined`.
- `content` is `string` — the raw text between raw-open and raw-close delimiters, not parsed for nested tags.

```ts
import { createSimpleRawHandlers } from "yume-dsl-rich-text";

const handlers = createSimpleRawHandlers(["code", "math", "latex"]);
// Type: Record<"code" | "math" | "latex", TagHandler>
```

---

## `declareMultilineTags(names)`

```ts
type MultilineForm = "raw" | "block";
type BlockTagInput = string | { tag: string; forms?: readonly MultilineForm[] };

function declareMultilineTags<const T extends readonly BlockTagInput[]>(
    names: T
): BlockTagInput[]
```

Does **not** create handlers. Only declares which tags need line-break normalization. Returns a `BlockTagInput[]` array to pass as `ParseOptions.blockTags`.

### What normalization does

For tags listed in `blockTags`, the parser strips:

- The leading `\n` (or `\r\n`) immediately after the raw-open `)%` or block-open `)*` delimiter
- The trailing `\n` (or `\r\n`) immediately before the `*end$$` or `%end$$` closer

This allows multiline tag content to start on the line after the opener and end on the line before the closer without injecting extra blank lines into the output.

### Input forms

- **Plain string** — normalization applies to **both** raw and block forms (backward compatible).
- **Object `{ tag, forms }`** — normalization restricted to the specified forms only.

### Auto-derivation

If `blockTags` is omitted from `ParseOptions`, the parser auto-derives the list from handlers: every tag whose handler has a `raw` or `block` method is treated as a block tag for normalization purposes. Provide `blockTags` explicitly only when you need to override the defaults.

### Examples

**Basic — all multiline forms normalized:**

```ts
import { declareMultilineTags, createParser } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers,
    blockTags: declareMultilineTags(["info", "warning", "collapse"]),
});
```

**Granular — code only normalizes in raw form:**

```ts
import { declareMultilineTags, createParser } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers,
    blockTags: declareMultilineTags([
        "info",                              // both raw and block forms
        "warning",                           // both raw and block forms
        { tag: "code", forms: ["raw"] },     // raw form only
    ]),
});
```

---

## Deprecated Helpers

The following helpers are deprecated and will be removed in a future version:

| Deprecated helper | Replacement |
|---|---|
| `createPipeBlockHandlers` | Use `createPipeHandlers` with a `block` method |
| `createPipeRawHandlers` | Use `createPipeHandlers` with a `raw` method |
| `createPassthroughTags` | Use `createSimpleInlineHandlers` |
