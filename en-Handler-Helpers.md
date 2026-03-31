# Handler Helpers

[Custom Tag Name Characters](en-Custom-Tag-Name-Characters) | [ParseOptions](en-ParseOptions)

You've got a dozen tags to register (bold, link, code…) and each one needs a handler object? That's tedious.
Handler helpers let you **register tags in bulk** — one line per tag.

> This page covers "how to register quickly". For lower-level control — manual pipe splitting, unescaping, character-level scanning — see [Handler Utilities](en-Handler-Utilities).
>
> **Signature note:** The `createPipeHandlers` callback signatures differ from the raw `TagHandler` interface. `createPipeHandlers` pre-parses pipe arguments for you, so the first parameter is `PipeArgs`, not raw `tokens` or `arg`. For the raw `TagHandler` signatures, see [Writing Tag Handlers](en-Writing-Tag-Handlers).

---

## When to use which

```
                    "I need to register tag handlers"
                            │
              ┌─────────────┼──────────────┐
              ▼             ▼              ▼
        Need pipe params?  Simple wrapper?  Just declare
        Multiple forms?    (no pipe)        line-break normalization?
              │             │              │
              ▼             ▼              ▼
     createPipeHandlers   createSimple*   declareMultilineTags
     (recommended, all-in-one) Handlers   (used with blockTags)
                            │
                  ┌─────────┼─────────┐
                  ▼         ▼         ▼
              Inline     Block      Raw
              Handlers   Handlers   Handlers
```

**Quick reference:**

| Helper                       | What it does                                                                                  | When to use                                                               |
|------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| `createPipeHandlers`         | One definition covers any combo of inline/raw/block, auto-parses pipe args                    | **Use this for most tags**                                                |
| `createSimpleInlineHandlers` | Pass a name array, get bulk inline wrappers                                                   | Simple tags like `["bold", "italic", "underline"]` that don't need params |
| `createSimpleBlockHandlers`  | Same, but block form                                                                          | Simple block wrappers                                                     |
| `createSimpleRawHandlers`    | Same, but raw form                                                                            | `["code", "math"]` — content that shouldn't be recursively parsed         |
| `declareMultilineTags`       | **Does not create handlers** — just tells the parser which tags need line-break normalization | Only when you need to override auto-derivation (usually you don't)        |

---

## `createPipeHandlers(definitions)`

```ts
function createPipeHandlers<const T extends Record<string, PipeHandlerDefinition>>(
    definitions: T
): { [K in keyof T]: TagHandler }
```

The recommended handler helper. Each callback receives pre-parsed `PipeArgs` — you never call `parsePipeArgs` yourself.

### `PipeHandlerDefinition` interface

```ts
interface PipeHandlerDefinition {
    inline?: (args: PipeArgs, ctx?: DslContext) => TokenDraft;
    raw?: (args: PipeArgs, content: string, ctx?: DslContext, rawArg?: string) => TokenDraft;
    block?: (args: PipeArgs, content: TextToken[], ctx?: DslContext, rawArg?: string) => TokenDraft;
}
```

The three form callbacks:

- **`inline(args, ctx)`** — `args` is a `PipeArgs` pre-parsed from inline child tokens. No `rawArg` because all content
  lives in the child tokens.
- **`raw(args, content, ctx, rawArg)`** — `args` parsed from the arg string; `content` is the raw body (plain string,
  not recursively parsed); `rawArg` is the original arg before pipe parsing.
- **`block(args, content, ctx, rawArg)`** — like raw, but `content` is `TextToken[]` (recursively parsed block body).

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

| Method                          | In a nutshell                                                                                     |
|---------------------------------|---------------------------------------------------------------------------------------------------|
| `parts`                         | Raw token segments split by pipe                                                                  |
| `has(i)`                        | Does segment i exist?                                                                             |
| `text(i)`                       | Plain text of segment i (unescaped, trimmed)                                                      |
| `materializedTokens(i)`         | Tokens of segment i (text unescaped, structure preserved)                                         |
| `materializedTailTokens(start)` | All segments from start merged into one array — for "label content that may itself contain pipes" |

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
        inline(args: PipeArgs, _ctx?: DslContext): TokenDraft {
            return {
                type: "link",
                url: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
    },

    // Inline + block: $$info(tip)$$ or $$info(tip)*\ncontent\n*end$$
    info: {
        inline(args: PipeArgs, _ctx?: DslContext): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: args.materializedTailTokens(1),
            };
        },
        block(args: PipeArgs, content: TextToken[], _ctx?: DslContext): TokenDraft {
            return {
                type: "info",
                title: args.text(0),
                value: content,
            };
        },
    },

    // Raw-only: $$code(ts)%\nconst x = 1;\n%end$$
    code: {
        raw(args: PipeArgs, content: string, _ctx?: DslContext): TokenDraft {
            return {
                type: "code",
                lang: args.text(0, "text"),
                value: content,
            };
        },
    },
});
```

---

## `createSimpleInlineHandlers(names)`

```ts
function createSimpleInlineHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

Pass a tag-name array, get bulk inline handlers. Each one auto-unescapes child tokens and wraps them as
`{ type: tagName, value: materializedTokens }`.

```ts
const handlers = createSimpleInlineHandlers(["bold", "italic", "underline"]);
// Equivalent to writing three { inline: (tokens, ctx) => ({ type: "bold", value: materializeTextTokens(tokens, ctx) }) }
```

---

## `createSimpleBlockHandlers(names)`

```ts
function createSimpleBlockHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

Bulk-generate block handlers. Each handler passes through arg and recursively-parsed content directly, without unescaping. Output: `{ type: tagName, arg, value: content }`.

```ts
const handlers = createSimpleBlockHandlers(["info", "warning", "collapse"]);
```

---

## `createSimpleRawHandlers(names)`

```ts
function createSimpleRawHandlers<const T extends readonly string[]>(
    names: T
): Record<T[number], TagHandler>
```

Bulk-generate raw handlers. Like block, but content is a `string` (not recursively parsed).

```ts
const handlers = createSimpleRawHandlers(["code", "math", "latex"]);
```

---

## `declareMultilineTags(names)`

```ts
function declareMultilineTags<const T extends readonly BlockTagInput[]>(
    names: T
): BlockTagInput[]
```

**Does not create handlers.** Only declares which tags need line-break normalization — strips the leading/trailing
newlines from multiline tag content so you don't get extra blank lines.

Usually **you don't need to call this** — the parser auto-derives from handlers. Only use it to override the defaults.

```ts
// Basic
blockTags: declareMultilineTags(["info", "warning", "collapse"])

// Granular: code only normalizes in raw form
blockTags: declareMultilineTags([
    "info",
    {tag: "code", forms: ["raw"]},
])
```

---

## Deprecated

| Deprecated                | Use instead                                |
|---------------------------|--------------------------------------------|
| `createPipeBlockHandlers` | `createPipeHandlers` with a `block` method |
| `createPipeRawHandlers`   | `createPipeHandlers` with a `raw` method   |
| `createPassthroughTags`   | `createSimpleInlineHandlers`               |
