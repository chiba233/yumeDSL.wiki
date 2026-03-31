# Exports

Complete reference of all public exports from `yume-dsl-rich-text`, organized by category.

---

## Core

| Export | Description |
|---|---|
| `parseRichText(input, options?)` | Parse rich-text DSL into [[Token-Structure\|TextToken]] array. Main entry point. |
| `stripRichText(input, syntax?)` | Strip all DSL tags and return plain text. |
| `createParser(options?)` | Create a reusable parser instance with baked-in options. |
| `parseStructural(input, options?)` | Parse structural-level DSL (sections, headings, etc.). |
| `printStructural(nodes)` | Serialize structural AST nodes back into DSL source text. |

---

## Configuration

| Export | Description |
|---|---|
| `DEFAULT_SYNTAX` | Built-in syntax configuration (`[`, `]`, `:`, etc.). |
| `createEasySyntax(overrides?)` | Create a custom syntax config with sensible defaults. See [[DSL-Syntax]]. |
| `createSyntax(config)` | Create a fully custom syntax config. See [[DSL-Syntax]]. |
| `DEFAULT_TAG_NAME` | Default tag name validation rules. |
| `createTagNameConfig(config)` | Create custom tag name validation rules. |
| `createEasyStableId(options?)` | Content-based ID factory (FNV-1a). See [[Token-Structure#stable-token-ids]]. |

---

## Handler Helpers

| Export | Description |
|---|---|
| `createPipeHandlers(definitions)` | Recommended. Pipe-aware handler definitions. See [[Handler-Helpers#createpipehandlersdefinitions]]. |
| `createSimpleInlineHandlers(names)` | Bulk-register inline wrappers. See [[Handler-Helpers#createsimpleinlinehandlers]]. |
| `createSimpleBlockHandlers(names)` | Bulk-register block wrappers. See [[Handler-Helpers#createsimpleblockhandlers]]. |
| `createSimpleRawHandlers(names)` | Bulk-register raw wrappers. See [[Handler-Helpers#createsimplerawhandlers]]. |
| `declareMultilineTags(names)` | Declare multiline tags for block treatment. See [[Handler-Helpers#declaremultilinetagsnames]]. |

---

## Handler Utilities -- Everyday

These are the utilities you will reach for most often inside [[Writing-Tag-Handlers|tag handlers]].

| Export | Signature | Description |
|---|---|---|
| `parsePipeArgs` | `(content: TextToken[]) => PipeArgs` | Parse pipe-separated segments from inline content into a `PipeArgs` object. |
| `parsePipeTextList` | `(content: TextToken[]) => string[]` | Parse pipe-separated segments as plain strings (no token materialization). |
| `extractText` | `(tokens: TextToken[]) => string` | Recursively extract plain text from a token tree. |
| `createTextToken` | `(value: string, ctx: DslContext) => TextToken` | Create a simple text token with a proper ID. |

### Examples

```ts
import {
  parsePipeArgs,
  parsePipeTextList,
  extractText,
  createTextToken,
} from 'yume-dsl-rich-text';

// parsePipeArgs -- when you need full PipeArgs inside a manual handler
const handler = {
  inline(content, ctx) {
    const args = parsePipeArgs(content);
    const url = args.text(0);
    const label = args.materializedTokens(1);
    return { type: 'link', href: url, children: label, value: '', id: ctx.id() };
  },
};

// parsePipeTextList -- when plain strings are enough
const parts = parsePipeTextList(tokens); // ['segment1', 'segment2']

// extractText -- flatten a token tree to a string
const plain = extractText(tokens); // "hello world"

// createTextToken -- manufacture a text node inside a handler
const node = createTextToken('hello', ctx); // { type: 'text', value: 'hello', id: 'rt-5' }
```

---

## Handler Utilities -- Advanced

Lower-level utilities for non-standard handler patterns.

| Export | Signature | Description |
|---|---|---|
| `parsePipeTextArgs` | `(content: TextToken[]) => PipeTextArgs` | Like `parsePipeArgs`, but only text-based (no token materialization). |
| `splitTokensByPipe` | `(tokens: TextToken[]) => TextToken[][]` | Split a flat token array at pipe boundaries. |
| `materializeTextTokens` | `(tokens: TextToken[]) => TextToken[]` | Force lazy token segments to materialize into concrete tokens. |
| `unescapeInline` | `(text: string, syntax: SyntaxConfig) => string` | Remove DSL escape sequences from a string. |
| `createToken` | `(draft: TokenDraft, ctx: DslContext) => TextToken` | Finalize a `TokenDraft` into a full `TextToken` with an assigned ID. |
| `readEscapedSequence` | `(input: string, pos: number, syntax: SyntaxConfig) => [string, number]` | Read one escaped character and return the unescaped value plus the new position. |

<details>
<summary>Advanced demo: custom handler with low-level utilities</summary>

```ts
import {
  splitTokensByPipe,
  materializeTextTokens,
  unescapeInline,
  createToken,
  type TagHandler,
  type TextToken,
  type DslContext,
} from 'yume-dsl-rich-text';

const tooltipHandler: TagHandler = {
  inline(content: TextToken[], ctx: DslContext): TextToken {
    // Split at pipes manually
    const segments = splitTokensByPipe(content);

    // First segment: the visible label (materialized)
    const label = segments[0] ? materializeTextTokens(segments[0]) : [];

    // Second segment: tooltip text (unescaped plain string)
    const rawTip = segments[1]
      ? segments[1].map((t) => t.value).join('')
      : '';
    const tip = unescapeInline(rawTip, ctx.syntax);

    // Build the final token from a draft
    return createToken(
      { type: 'tooltip', children: label, tip, value: '' },
      ctx,
    );
  },
};
```

</details>

---

## Token Traversal

| Export | Signature | Description |
|---|---|---|
| `walkTokens` | `(tokens: TextToken[], visitor: Visitor) => void` | Depth-first traversal of a token tree. |
| `mapTokens` | `(tokens: TextToken[], fn: MapFn) => TextToken[]` | Map over a token tree, returning a new tree with transformed tokens. |

### Examples

```ts
import { walkTokens, mapTokens } from 'yume-dsl-rich-text';

// walkTokens -- collect all link URLs
const urls: string[] = [];
walkTokens(tokens, (token) => {
  if (token.type === 'link') {
    urls.push(token.href as string);
  }
});

// mapTokens -- strip all bold formatting, keeping children
const stripped = mapTokens(tokens, (token) => {
  if (token.type === 'bold') {
    return (token as { children: TextToken[] }).children;
  }
  return token;
});
```

---

## Position Tracking

| Export | Signature | Description |
|---|---|---|
| `buildPositionTracker` | `(input: string, baseOffset?: number) => PositionTracker` | Create a position tracker for source-mapping tokens back to input locations. |

Pass `trackPositions: true` in [[ParseOptions]] to enable automatic position tracking, or create a tracker manually and supply it via `options.tracker`.

---

## `DslContext`

The context object passed to every handler callback.

```ts
interface DslContext {
  id(): string;
  syntax: SyntaxConfig;
  parse(input: string): TextToken[];
  onError?: (error: { message: string }) => void;
}
```

| Field | Type | Description |
|---|---|---|
| `id()` | `() => string` | Generate the next token ID. Call once per token you create. |
| `syntax` | `SyntaxConfig` | The active syntax configuration. Useful for unescaping or manual parsing. |
| `parse(input)` | `(input: string) => TextToken[]` | Re-enter the parser to parse a sub-expression. Respects the current depth limit. |
| `onError` | `((error) => void) \| undefined` | Report a non-fatal error. Only present when the caller provided `onError` in [[ParseOptions]]. |

### When is `DslContext` needed?

- **Always** -- every handler receives it as the last argument.
- Call `ctx.id()` for each token you create to ensure unique IDs.
- Use `ctx.parse()` when you need to recursively parse a string that is not automatically parsed by the framework (rare).
- Use `ctx.syntax` if you need to unescape text or inspect syntax delimiters.

### Examples

```ts
// Inline handler using context
const handler = {
  inline(content: TextToken[], ctx: DslContext): TextToken {
    return { type: 'emphasis', children: content, value: '', id: ctx.id() };
  },
};

// Raw handler with error reporting
const codeHandler = {
  raw(content: string, ctx: DslContext): TextToken {
    if (!content.trim()) {
      ctx.onError?.({ message: 'Empty code block' });
    }
    return { type: 'code', value: content, id: ctx.id() };
  },
};

// Using ctx.parse() for recursive parsing
const customHandler = {
  raw(content: string, ctx: DslContext): TextToken {
    const inner = ctx.parse(content); // re-enter parser
    return { type: 'custom', children: inner, value: '', id: ctx.id() };
  },
};
```
