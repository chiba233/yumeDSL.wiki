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
    handlers: { bold: { inline: (t, ctx) => ({ type: "bold", value: t }) } },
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
    handlers: { bold: { inline: (t, ctx) => ({ type: "bold", value: t }) } },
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

Parser-core benchmarks are now centralized on [Performance](en-Performance).
This page mainly keeps the position-tracking-specific cost model and examples.

With tracking off, there's no extra cost at all. With it on, the impact is small for most use cases.

| State | Cost |
|-------|------|
| `trackPositions: false` (default) | No line table, no position objects, near-zero overhead |
| `trackPositions: true` | Line table built by scanning the text once, each lookup is a binary search |

### Tracking overhead

Real benchmark numbers (~200 KB input, 2562 tokens, 1281 real tag nodes).
Test environment: HiSilicon TaiShan-v110 (Kunpeng 920) 24-core aarch64 / 32 GB / Node v24.14.0.
Each item run 3 rounds × 5 iterations per round (with warmup), averaged across all three rounds.

| API | Without tracking | With tracking | Overhead |
|-----|-----------------|---------------|----------|
| parseRichText | ~33 ms | ~34 ms | Negligible |
| parseStructural | ~29 ms | ~30 ms | ~3% |

parseRichText's tracking overhead remains negligible — the position-object allocation cost is a tiny fraction of the overall parse time.
parseStructural's ~3% overhead comes from structural nodes each requiring a binary-search lookup on the line-offset table, but the absolute cost is minimal.

---

## Incremental parsing in practice: how fast is parseSlice?

The benchmarks above show that "tracking itself is cheap". But the real payoff is: **combined with `parseSlice` (from `yume-dsl-token-walker`), you can re-parse only the changed region instead of the whole document.**

### Scenario

The same ~200 KB document (210K chars, 2562 tokens). The user edits one word inside a `$$bold(...)$$` tag in the middle (a 36-character node). You need the updated token tree.

### Three strategies compared

```
Strategy A: full parseRichText
┌──────────────────────────────────────────────┐
│  Re-parse the entire 200 KB with parseRichText│
│  ≈ 33 ms                                      │
└──────────────────────────────────────────────┘

Strategy B: full parseStructural (rebuild every time)
┌──────────────────────────────────────────────┐
│  Similar speed to A, but gives you the        │
│  structural tree for incremental updates      │
│  ≈ 29 ms                                      │
└──────────────────────────────────────────────┘

Strategy C: parseStructural (cached) + parseSlice (incremental)  ← recommended
┌──────────────────────────────────────────────┐
│  First time: parseStructural to build tree    │
│  ≈ 29 ms                                      │
│  Each subsequent edit:                        │
│    1. nodeAtOffset to locate the node         │
│       ≈ 0.143 ms                              │
│    2. parseSlice to parse that node only      │
│       ≈ 0.025 ms                              │
│                                               │
│  Incremental update total ≈ 0.17 ms           │
└──────────────────────────────────────────────┘
```

### Measured data

| Step | Time | Notes |
|------|------|-------|
| Full `parseRichText` | ~33 ms | Full 200 KB parse |
| Full `parseStructural` + tracking | ~30 ms | Tag boundaries only, no handlers |
| `nodeAtOffset` locate | ~0.143 ms | Traverse structural tree, locate hit node |
| `parseSlice` incremental parse | ~0.025 ms | Parse only the 36-char slice |
| `buildPositionTracker` rebuild | ~1.056 ms | Full-text line table scan (only when newlines change) |
| **Incremental total (locate + slice)** | **~0.17 ms** | **Cursor-local reparse over the touched region** |

### Why parseSlice is still faster

Since v1.1.1, parseRichText is nearly as fast as parseStructural (~33 ms vs ~29 ms on 200 KB) thanks to internal optimizations. However, both still scan the entire document. parseSlice extracts just the changed node's span (36 characters here) and runs parseRichText on that tiny slice — the other 200 KB+ is never touched.

parseSlice's cost is proportional to the **slice size**, not the **document size**. A 36-char tag takes ~0.025 ms whether it's in a 10 KB or 200 KB document. For keystroke-level real-time editing, that means you can keep reparsing work local instead of rescanning the whole document on every update.

### Code: full vs incremental

```ts
import { createParser, createSimpleInlineHandlers, buildPositionTracker } from "yume-dsl-rich-text";
import { parseSlice, nodeAtOffset } from "yume-dsl-token-walker";

const parser = createParser({
    handlers: createSimpleInlineHandlers(["bold", "italic", "color"]),
});

// ── 200 KB document ──
let fullText = buildLargeDocument(); // ~200 KB of DSL text

// ═══════════════════════════════════════════
// Strategy A: full — re-parse everything on each edit
// ═══════════════════════════════════════════
const tokensA = parser.parse(fullText);
// ≈ 33 ms, paid on every single edit

// ═══════════════════════════════════════════
// Strategy C: incremental — build tree once, re-parse only the changed region
// ═══════════════════════════════════════════

// Step 1: build structural tree (once)
let tree = parser.structural(fullText, { trackPositions: true });
// ≈ 29 ms

// Step 2: build tracker (once)
let tracker = buildPositionTracker(fullText);

// ── User edits content near offset 105407 ──
const editOffset = 105407;
fullText = applyEdit(fullText, editOffset, "old", "new");

// Step 3: locate which node the edit falls in (≈ 0.14 ms)
const hitNode = nodeAtOffset(tree, editOffset);

// Step 4: parse only that node (≈ 0.025 ms)
if (hitNode?.position) {
    const freshTokens = parseSlice(fullText, hitNode.position, parser, tracker);
    // freshTokens have correct offset/line/column pointing to the original text
}
```

### Key takeaways

1. **Build the tracker once.** `buildPositionTracker` scans the full text to build a line-offset table (200 KB ≈ 1 ms). If the newline structure hasn't changed (only inline content edited), the old tracker is still valid. When newlines are inserted/deleted, rebuild — but 1 ms is trivial compared to a full re-parse.

2. **parseStructural gives you the structural tree.** Since v1.1.1, parseRichText and parseStructural run at similar speeds (~33 ms vs ~29 ms on 200 KB). The reason to use parseStructural in the incremental pipeline is not speed — it is that parseStructural produces the structural tree needed by `nodeAtOffset` to locate which node was edited, enabling parseSlice to re-parse only that node.

3. **parseSlice cost scales with slice size, not document size.** A 36-char tag takes the same time in a 10 KB or 200 KB document.

4. **Positions auto-map back to the original text.** With a tracker, parseSlice returns tokens whose `position.line` / `position.column` point directly at the original full-text coordinates — no manual conversion needed.

### When to use it (and when not to)

| Scenario | Recommendation |
|----------|---------------|
| One-shot parsing (SSG, build time) | Just use `parseRichText` directly, no need for a two-step pipeline |
| Editor live preview, document < 200 KB | Just use `parseRichText` directly — ~33 ms on 200 KB is well within interactive budget |
| Editor live preview, document > 500 KB | `parseStructural` + `parseSlice`, full re-parse may exceed frame budget |
| Per-keystroke re-render | Use incremental — even ~33 ms per keystroke adds perceptible lag at typing speed |
| Batch-linting hundreds of files | `parseStructural` + `lintStructural` is the right choice for structure-only analysis |
