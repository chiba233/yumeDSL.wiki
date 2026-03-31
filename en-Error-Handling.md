# Error Handling

[Source Position Tracking](en-Source-Position-Tracking) | [Vue 3 Rendering](en-Vue-3-Rendering)

The parser **never throws**. Broken tags? Degraded to plain text, output continues.
You can pass an `onError` callback to collect errors, or just ignore them — silent by default.

---

## How errors flow

```
DSL source text
    │
    ▼
Parser scans
    │
    ├─ Tag OK → TextToken (normal output)
    │
    └─ Tag broken → degrade to plain text
                    │
                    ├─ onError provided? → call it with ParseError
                    └─ not provided?     → silently discard, keep parsing
```

**Core principle: no matter how bad the input, never crash — just degrade.**

---

## onError Callback

```ts
const errors: ParseError[] = [];
parseRichText("$$bold(unclosed", {
    onError: (error) => errors.push(error),
});
// errors[0]:
// {
//   code: "INLINE_NOT_CLOSED",
//   message: "(L1:C1) Inline tag not closed:  >>>$$bold(<<< unclosed",
//   line: 1,
//   column: 1,
//   snippet: " >>>$$bold(<<< unclosed"
// }
```

If onError omitted: errors silently discarded. Parser never throws.

---

## ParseError Interface

```ts
interface ParseError {
    code: ErrorCode;
    message: string;
    line: number;
    column: number;
    snippet: string;
}
```

| Field | What it is |
|-------|-----------|
| `code` | Error code (ErrorCode union type), exhaustive switch possible |
| `message` | Human-readable with `(L1:C1)` prefix and `>>>`...`<<<` markers |
| `line` / `column` | 1-indexed. When `trackPositions` is active, reuses the same line-offset table |
| `snippet` | Context around the error, `>>>` `<<<` mark the problematic span |

---

## Error Codes

```ts
type ErrorCode =
    | "DEPTH_LIMIT"
    | "UNEXPECTED_CLOSE"
    | "INLINE_NOT_CLOSED"
    | "BLOCK_NOT_CLOSED"
    | "BLOCK_CLOSE_MALFORMED"
    | "RAW_NOT_CLOSED"
    | "RAW_CLOSE_MALFORMED";
```

| Code | What happened | Example trigger |
|------|-------------|-----------------|
| `DEPTH_LIMIT` | Nesting too deep, exceeded depthLimit | 51 levels of `$$a($$b(...` |
| `UNEXPECTED_CLOSE` | Stray close tag with no matching open | lone `)$$` |
| `INLINE_NOT_CLOSED` | Inline tag opened but never closed | `$$bold(unclosed` |
| `BLOCK_NOT_CLOSED` | Block close marker missing | `$$info()*` content but no `*end$$` |
| `BLOCK_CLOSE_MALFORMED` | Block close exists but wrong format | `*end$$` not on its own line |
| `RAW_NOT_CLOSED` | Raw close marker missing | `$$code()%` content but no `%end$$` |
| `RAW_CLOSE_MALFORMED` | Raw close exists but wrong format | `%end$$` not on its own line |

---

## Graceful Degradation

The parser **NEVER** throws on malformed input. Every error scenario takes the degradation path:

```
Error type                  Degradation result
─────────────────────────────────────────
Unregistered tag            → content unwrapped as plain text
Unsupported form            → entire markup becomes plain text
allowForms restriction      → disabled forms treated as unsupported
Unclosed tag                → opening markup recovered as plain text
```

### Unregistered tags -> plain text

Tags not in handlers: content unwrapped as plain text.

```ts
dsl.parse("$$italic(goodbye)$$");
// italic not registered -> [{type: "text", value: "goodbye"}]
```

### Unsupported form -> fallback text

Handler only has inline, tag used as raw → entire markup becomes plain text.

### allowForms restriction -> form stripped

Disabled forms treated as unsupported even if handler supports them.

### Unclosed tags -> partial text recovery

Parser reports error, opening markup recovered as plain text. No exception thrown.
