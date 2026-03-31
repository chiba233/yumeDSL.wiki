# Source Position Tracking

[Token Traversal](en-Token-Traversal) | [Error Handling](en-Error-Handling)

Your DSL source is a blob of text. After parsing it becomes a token tree — but when the user makes a mistake, how do you tell them "line 3, column 12 has a problem"?
That's what position tracking does: **stamp every token with its exact coordinates in the source**.

---

## How it works

```
                        Source text
                            │
                   trackPositions: true
                            │
                  ┌─────────┴──────────┐
                  ▼                     ▼
           buildPositionTracker     Parser scan
          (scan text once,          (normal parse flow)
           build line table)
                  │                     │
                  ▼                     ▼
           PositionTracker          On token emit:
             .resolve(offset)       look up table → fill position
           (binary search on
            the line table)
                                        │
                                        ▼
                              TextToken.position = {
                                start: { offset, line, column },
                                end:   { offset, line, column }
                              }
```

**When off (default):** no table, no coordinates, near-zero cost.
**When on:** table built by scanning the text once, each coordinate lookup is a binary search — both fast.

---

## Turning it on

Pass `trackPositions: true` to parseRichText or parseStructural. Both support it:
- `parseRichText` → coordinates appear on `TextToken.position`
- `parseStructural` → coordinates appear on `StructuralNode.position`

```ts
const tokens = parseRichText("hello $$bold(world)$$", {
    handlers: { bold: { inline: (t, _ctx) => ({ type: "bold", value: t }) } },
    trackPositions: true,
});

// tokens[0].position → { start: {offset:0, line:1, column:1}, end: {offset:6, line:1, column:7} }
// tokens[1].position → { start: {offset:6, line:1, column:7}, end: {offset:21, line:1, column:22} }
```

---

## What coordinates look like

### SourcePosition

```ts
interface SourcePosition {
    offset: number;   // 0-indexed, UTF-16 code unit offset
    line: number;      // 1-indexed
    column: number;    // 1-indexed
}
```

### SourceSpan

```ts
interface SourceSpan {
    start: SourcePosition;
    end: SourcePosition;
}
```

Every token's `position` is a `SourceSpan` — marking where it starts and ends in the source.

---

## buildPositionTracker(text)

```ts
function buildPositionTracker(text: string): PositionTracker
```

The engine behind position tracking. What it does isn't complicated:

1. **Scan the text once**, recording the offset after every newline (i.e. the first character of each line) into a line-offset table
2. **Return a PositionTracker** with a `resolve(offset)` method
3. You give `resolve` an offset, it does a binary search on the line-offset table and tells you which line and column that offset falls on

```ts
interface PositionTracker {
    resolve(offset: number): SourcePosition;
}
```

> **Important:** build it once and reuse it. Don't rebuild per slice — the next section explains why.

---

## Parsing Substrings: baseOffset and tracker

In practice you often need to **parse just a portion of a larger document** — say, extracting a DSL block from a Markdown file.
Coordinates get tricky: the parser sees a slice, but you want error positions to point at the original document.

```
Full document:  "first line\nprefix $$bold(world)$$ suffix"
                                    ↑ offset 18
Slice:          "$$bold(world)$$"
                    ↑ offset 0 in slice, but 18 in the original
```

### Two modes compared

```
Mode A: baseOffset only               Mode B: baseOffset + tracker (recommended)
┌──────────────────────┐              ┌──────────────────────┐
│ offset ✅ shifted      │              │ offset ✅ shifted      │
│ line   ❌ local to slice│             │ line   ✅ original doc │
│ column ❌ local to slice│             │ column ✅ original doc │
└──────────────────────┘              └──────────────────────┘
```

### Recommended approach

```ts
const fullText = "first line\nprefix $$bold(world)$$ suffix";
const tracker = buildPositionTracker(fullText);  // build once!
const start = 18;
const slice = fullText.slice(start, 33);

const tokens = parseRichText(slice, {
    handlers: { bold: { inline: (t, _ctx) => ({ type: "bold", value: t }) } },
    trackPositions: true,
    baseOffset: start,   // tell the parser where the slice starts
    tracker,             // use the original doc's line table for line/column
});

// tokens[0].position.start.offset → 18  (absolute in original)
// tokens[0].position.start.line   → 2   (line 2 in original)
// tokens[0].position.start.column → 8   (column 8 in original)
```

---

## parseRichText vs parseStructural position differences

The two APIs have different position semantics: **parseRichText reflects the normalized render range, parseStructural reflects the raw source range.**

This means the same source gives different `position.end` values. Given `$$info()*\nhello\n*end$$\nnext` (27 chars):

```
                          parseRichText end
                          ↓
$$info()*\nhello\n*end$$\n next
                        ↑
                        parseStructural end
```

| API | info's end.offset | Why |
|-----|-------------------|-----|
| parseRichText | 23 (consumes trailing `\n`) | Block normalization eats the newline |
| parseStructural | 22 (stops at `$$`) | Raw syntax position, no normalization |

**Block children too:** parseRichText adjusts offsets for leading-newline normalization; parseStructural gives you raw positions.

---

## Performance

With tracking off, there's no extra cost at all. With it on, the impact is small for most use cases.

| State | Cost |
|-------|------|
| `trackPositions: false` (default) | No line table, no position objects, near-zero overhead |
| `trackPositions: true` | Line table built by scanning the text once, each lookup is a binary search |

Here are rough numbers from the library's internal benchmarks (~48 KB input), for reference:

| API | Without tracking | With tracking | Overhead |
|-----|-----------------|---------------|----------|
| parseRichText | ~360 ms | ~360 ms | Within measurement noise |
| parseStructural | ~7.1 ms | ~7.6 ms | ~7% |

For typical text sizes, the extra cost is usually negligible. The 7% on parseStructural comes from having more structural nodes that each need coordinates computed; parseRichText produces fewer tokens, so the overhead is too small to measure reliably.
