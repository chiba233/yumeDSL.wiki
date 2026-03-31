# ParseOptions

[Handler Helpers](en-Handler-Helpers) | [Token Structure](en-Token-Structure)

Configuration interfaces accepted by `parseRichText`, `createParser`, and `parseStructural`.

---

## `ParserBaseOptions` (shared base)

All option interfaces extend this base.

```ts
interface ParserBaseOptions {
    handlers?: Record<string, TagHandler>;
    allowForms?: readonly TagForm[];
    depthLimit?: number;
    syntax?: Partial<SyntaxInput>;
    tagName?: Partial<TagNameConfig>;
    baseOffset?: number;
    tracker?: PositionTracker;
}
```

### `handlers`

```ts
handlers?: Record<string, TagHandler>
```

Tag name to handler definition map. Keys are tag names, values are `TagHandler` objects (see [Writing Tag Handlers](en-Writing-Tag-Handlers)). Tags not present in `handlers` are unrecognized and degrade gracefully — they are preserved as literal text in the output rather than causing parse errors.

Use [Handler Helpers](en-Handler-Helpers) (`createPipeHandlers`, `createSimpleInlineHandlers`, etc.) to build handler maps without repetitive boilerplate.

### `allowForms`

```ts
type TagForm = "inline" | "raw" | "block";
allowForms?: readonly TagForm[]
```

Restrict which tag forms the parser accepts globally. Forms not listed are treated as if the handler does not support them — the parser degrades gracefully (outputs the tag syntax as literal text). Default: all forms enabled (`["inline", "raw", "block"]`).

This applies globally to **all** tags, including unregistered ones. If `"inline"` is not in the array, even `$$unknown(...)$$` is preserved literally instead of being recognized as tag syntax.

**Examples:**

```ts
// Inline-only — ideal for user-generated content where block/raw are unsafe
parseRichText(input, {
    handlers,
    allowForms: ["inline"],
});

// Inline + block but no raw — prevent raw content injection
parseRichText(input, {
    handlers,
    allowForms: ["inline", "block"],
});

// All forms (default behavior, explicit for clarity)
parseRichText(input, {
    handlers,
    allowForms: ["inline", "raw", "block"],
});
```

### `depthLimit`

```ts
depthLimit?: number
```

Maximum nesting depth for recursive tag parsing. Default: **50**. When exceeded, a `DEPTH_LIMIT` error is reported via `onError` (if provided) and the offending tag degrades to literal text.

This prevents stack overflow on deeply nested or malicious input.

### `syntax`

```ts
syntax?: Partial<SyntaxInput>
```

Override DSL syntax tokens. Accepts a partial object — only the tokens you specify are overridden; the rest keep their defaults (the `$$tag(...)$$` family). See [Custom Syntax](en-Custom-Syntax) for the full `SyntaxInput` interface and examples.

```ts
interface SyntaxInput {
    tagPrefix: string;    // default: "$$"
    tagOpen: string;      // default: "("
    tagClose: string;     // default: ")$$"
    tagDivider: string;   // default: "|"
    endTag: string;       // default: "end$$"
    rawOpen: string;      // default: ")%"
    blockOpen: string;    // default: ")*"
    blockClose: string;   // default: "*end$$"
    rawClose: string;     // default: "%end$$"
    escapeChar: string;   // default: "\\"
}
```

### `tagName`

```ts
tagName?: Partial<TagNameConfig>
```

Override tag name character recognition rules. Accepts a partial object. See [Custom Tag Name Characters](en-Custom-Tag-Name-Characters) for the full `TagNameConfig` interface.

```ts
interface TagNameConfig {
    isTagStartChar: (char: string) => boolean;
    isTagChar: (char: string) => boolean;
}
```

- `isTagStartChar` — decide whether a character may start a tag name.
- `isTagChar` — decide whether a character may appear after the first tag-name character.

### `baseOffset`

```ts
baseOffset?: number
```

Default: **0**. Shifts all `offset` values in source positions when `trackPositions` is enabled. Use this when parsing a substring that starts at a non-zero offset in the original document so that positions are reported relative to the original source.

When used alone, only `offset` is shifted; `line`/`column` remain local to the substring. For fully correct `line`/`column`, also pass a `tracker` built from the original full document.

### `tracker`

```ts
tracker?: PositionTracker
```

A pre-built position tracker from the original full document, created via `buildPositionTracker(fullText)`. When provided together with `baseOffset`, all position fields (`offset`, `line`, `column`) are resolved against the original document rather than the substring being parsed.

Requires `trackPositions: true` to have any effect.

```ts
interface PositionTracker {
    resolve(offset: number): SourcePosition;
}

interface SourcePosition {
    offset: number;
    line: number;
    column: number;
}
```

---

## `ParseOptions` (extends `ParserBaseOptions`)

Used by `parseRichText` and `createParser`.

```ts
interface ParseOptions extends ParserBaseOptions {
    createId?: CreateId;
    blockTags?: readonly BlockTagInput[];
    mode?: "render";
    onError?: (error: ParseError) => void;
    trackPositions?: boolean;
}
```

### `createId`

```ts
type CreateId = (token: TokenDraft) => string;
createId?: CreateId
```

Override token ID generation. Receives the `TokenDraft` (before `id` is assigned) and must return a unique string.

Default: a parse-local sequential counter producing `rt-0`, `rt-1`, `rt-2`, ... IDs are deterministic within a single parse call but change if tokens are added, removed, or reordered.

For content-based stable IDs that survive surrounding edits, use `createEasyStableId()`. See [Stable Token IDs](en-Stable-Token-IDs).

```ts
import { createEasyStableId, parseRichText } from "yume-dsl-rich-text";

const tokens = parseRichText(input, {
    handlers,
    createId: createEasyStableId(),
});
```

### `blockTags`

```ts
type MultilineForm = "raw" | "block";
type BlockTagInput = string | { tag: string; forms?: readonly MultilineForm[] };
blockTags?: readonly BlockTagInput[]
```

Tags that receive block-level line-break normalization. Accepts plain strings (both forms normalized) or `{ tag, forms }` objects (specific forms only). Build with `declareMultilineTags()`.

**Auto-derivation:** if `blockTags` is omitted, the parser auto-derives the list from `handlers` — every tag whose handler has a `raw` or `block` method is included. Provide `blockTags` explicitly only when you need to override the defaults.

See [Handler Helpers](en-Handler-Helpers) for details on `declareMultilineTags`.

### `mode`

```ts
mode?: "render"
```

**Deprecated.** The only accepted value is `"render"`. This field exists for backward compatibility; omit it in new code. Use `parseStructural` directly for syntax-highlighting use cases. See [Deprecated API](en-Deprecated-API).

### `onError`

```ts
(error: ParseError) => void
onError?: (error: ParseError) => void
```

Called for every parse error encountered during parsing. If omitted, errors are **silently discarded** — the parser degrades gracefully and continues.

```ts
interface ParseError {
    code: ErrorCode;
    message: string;
    line: number;
    column: number;
    snippet: string;
}

type ErrorCode =
    | "DEPTH_LIMIT"
    | "UNEXPECTED_CLOSE"
    | "INLINE_NOT_CLOSED"
    | "BLOCK_NOT_CLOSED"
    | "BLOCK_CLOSE_MALFORMED"
    | "RAW_NOT_CLOSED"
    | "RAW_CLOSE_MALFORMED";
```

See [Error Handling](en-Error-Handling) for error code details and recovery strategies.

**Example:**

```ts
const errors: ParseError[] = [];
const tokens = parseRichText(input, {
    handlers,
    onError: (err) => errors.push(err),
});
// tokens contains best-effort output; errors contains all issues
```

### `trackPositions`

```ts
trackPositions?: boolean
```

Default: **false**. When `true`, every `TextToken` in the output receives a `position` property with a `SourceSpan` describing its start and end location in the source text.

```ts
interface SourceSpan {
    start: SourcePosition;
    end: SourcePosition;
}

interface SourcePosition {
    offset: number;
    line: number;
    column: number;
}
```

See [Source Position Tracking](en-Source-Position-Tracking) for usage patterns and substring parsing with `baseOffset`/`tracker`.

---

## `StructuralParseOptions` (extends `ParserBaseOptions`)

Used by `parseStructural`. Extends `ParserBaseOptions` with a minimal set of additions.

```ts
interface StructuralParseOptions extends ParserBaseOptions {
    trackPositions?: boolean;
}
```

### `trackPositions`

```ts
trackPositions?: boolean
```

Default: **false**. When `true`, every `StructuralNode` receives a `position` property with source location data.

All other fields are inherited from `ParserBaseOptions` (see above).

`StructuralParseOptions` does **not** include `createId`, `blockTags`, `onError`, or `mode`. The structural parser produces `StructuralNode` trees (not `TextToken` arrays), does not assign IDs, does not perform line-break normalization, and accepts all syntactically valid tags without handler registration.
