# Getting Started

[Home](Home) | Next: [DSL Syntax](en-DSL-Syntax)

## Install

```bash
npm install yume-dsl-rich-text   # or pnpm add / yarn add
```

## Three steps

### 1. Create a parser

```ts
import {
    createParser,
    createSimpleInlineHandlers,
    createSimpleBlockHandlers,
    createSimpleRawHandlers,
} from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        ...createSimpleInlineHandlers(["bold", "italic", "underline", "strike"]),
        ...createSimpleBlockHandlers(["info", "warning"]),
        ...createSimpleRawHandlers(["code"]),
    },
});
```

What each helper does:

| Helper | Creates | Tag form |
|--------|---------|----------|
| `createSimpleInlineHandlers` | Inline handlers (pass through children) | `$$tag(content)$$` |
| `createSimpleBlockHandlers` | Block handlers (recursively parse content) | `$$tag(arg)* ... *end$$` |
| `createSimpleRawHandlers` | Raw handlers (capture content verbatim) | `$$tag(arg)% ... %end$$` |

### 2. Parse

```ts
const tokens = dsl.parse("Hello $$bold(world)$$!");
```

Result:

```ts
[
    { type: "text", value: "Hello ", id: "rt-0" },
    {
        type: "bold",
        value: [{ type: "text", value: "world", id: "rt-1" }],
        id: "rt-2",
    },
    { type: "text", value: "!", id: "rt-3" },
]
```

Each token has:
- `type` — `"text"` for plain text, or the type returned by your handler (usually the tag name)
- `value` — string for text tokens, child token array for inline/block tags
- `id` — unique within a parse

> **About `ctx`:** You'll see handler callbacks take a `ctx` parameter in the examples. You don't need to know what it is — the parser passes it to you, just include it. See [DslContext](en-DslContext) if you're curious.

### 3. Strip to plain text

```ts
const plain = dsl.strip("Hello $$bold(world)$$!");
// "Hello world!"
```

Useful for search indexing, plain-text previews, or accessibility fallbacks.

---

## What to read next

1. **[DSL Syntax](en-DSL-Syntax)** — three tag forms, pipe parameters, escapes
2. **[API Reference](en-API-Reference)** — createParser, parseRichText, parseStructural, etc.
3. **[Handler Helpers](en-Handler-Helpers)** — bulk handler factories
4. **[Writing Tag Handlers](en-Writing-Tag-Handlers)** — detailed guide to manual handlers
5. **[Exports](en-Exports)** — every function, type, and constant exported
