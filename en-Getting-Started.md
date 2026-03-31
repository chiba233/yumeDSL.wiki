# Getting Started

[Home](Home) | Next: [DSL Syntax](en-DSL-Syntax)

## Install

```bash
# npm
npm install yume-dsl-rich-text

# pnpm
pnpm add yume-dsl-rich-text

# yarn
yarn add yume-dsl-rich-text
```

## Quick Start

### 1. Create a Parser with Handlers

Use the built-in helper factories to declare tag handlers and multiline tags, then pass everything to `createParser`:

```ts
import {
    createParser,
    createSimpleInlineHandlers,
    createSimpleBlockHandlers,
    createSimpleRawHandlers,
    declareMultilineTags,
} from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        // Inline tags: $$bold(text)$$, $$italic(text)$$, etc.
        ...createSimpleInlineHandlers(["bold", "italic", "underline", "strike"]),

        // Block tags: $$info(title)* ... *end$$, $$warning(title)* ... *end$$
        ...createSimpleBlockHandlers(["info", "warning"]),

        // Raw tags: $$code(lang)% ... %end$$
        ...createSimpleRawHandlers(["code"]),
    },
    // Declare which tags use multiline content (block and raw forms).
    // This enables line-break normalization for these tags.
    blockTags: declareMultilineTags(["info", "warning", "code"]),
});
```

**What each helper does:**

| Helper | Creates | Tag form |
|---|---|---|
| `createSimpleInlineHandlers(names)` | Inline handlers that pass through child tokens | `$$tag(content)$$` |
| `createSimpleBlockHandlers(names)` | Block handlers that recursively parse content | `$$tag(arg)* ... *end$$` |
| `createSimpleRawHandlers(names)` | Raw handlers that capture content verbatim | `$$tag(arg)% ... %end$$` |
| `declareMultilineTags(names)` | Block-tag lookup for line-break normalization | Used by block and raw tags |

### 2. Parse

Call `dsl.parse()` to transform DSL markup into a token tree:

```ts
const tokens = dsl.parse("Hello $$bold(world)$$!");
```

The result is an array of tokens:

```ts
[
    { type: "text", value: "Hello ", id: "rt-0" },
    {
        type: "bold",
        value: [
            { type: "text", value: "world", id: "rt-1" }
        ],
        id: "rt-2"
    },
    { type: "text", value: "!", id: "rt-3" },
]
```

Each token has:
- `type` -- `"text"` for plain text, or the tag name for handler-produced tokens.
- `value` -- a string for text tokens, or an array of child tokens for inline/block tags.
- `id` -- a parse-local unique identifier (e.g. `"rt-0"`, `"rt-1"`, ...).

### 3. Strip to Plain Text

Call `dsl.strip()` to extract only the text content, discarding all markup:

```ts
const plain = dsl.strip("Hello $$bold(world)$$!");
// "Hello world!"
```

This is useful for search indexing, plain-text previews, or accessibility fallbacks.

## Recommended Reading Order

1. **Getting Started** (you are here)
2. **[DSL Syntax](en-DSL-Syntax)** -- learn the three tag forms (inline, raw, block), pipe parameters, and escape sequences.
3. **[API Reference](en-API-Reference)** -- full documentation for `createParser`, `parseRichText`, `stripRichText`, `parseStructural`, and `printStructural`.
4. **[Handler Helpers](en-Handler-Helpers)** -- bulk handler factories (`createSimpleInlineHandlers`, `createPipeHandlers`, etc.) and `declareMultilineTags`.
5. **[Writing Tag Handlers](en-Writing-Tag-Handlers)** -- how to write custom `TagHandler` objects with `inline`, `raw`, and `block` methods.
6. **[Exports](en-Exports)** -- complete list of every function, type, and constant exported by the package.
