# Incremental Structural Parse

[Source Position Tracking](en-Source-Position-Tracking) | [API Reference](en-API-Reference)

## Overview

`createIncrementalStructural` is a factory that pre-resolves parser configuration once and returns two pure functions:

- **`parse(source)`** — full structural parse, equivalent to `parseStructural` with `trackPositions: true`
- **`update(doc, edit, newSource)`** — update a previously parsed document after an edit

Both return an `IncrementalDocument` whose `.tree` is a plain `StructuralNode[]` — the same type as `parseStructural` output. All downstream APIs (`nodeAtOffset`, `parseSlice`, `lintStructural`, etc.) work without changes.

---

## Why a separate factory?

`createIncrementalStructural` wraps a `Parser` and adds two things: zone metadata on the output, and an `update` function whose signature is designed for future incremental optimization. Currently `update` delegates to a full reparse — `doc` and `edit` are reserved parameters that will be used once parser-level safe-offset tracking lands.

The factory exists to lock the API shape now so consumers can adopt it without code changes when the optimization arrives:

```ts
import { createParser, createIncrementalStructural } from "yume-dsl-rich-text";

const parser = createParser({ handlers: { /* ... */ } });
const inc = createIncrementalStructural(parser);

// Initial parse — same result as parseStructural(source, { trackPositions: true })
let doc = inc.parse(source);

// After user edits offset 100..105 → "hello"
doc = inc.update(doc, {
    startOffset: 100,
    oldEndOffset: 105,
    newText: "hello",
}, newSource);

doc.tree;   // StructuralNode[] — use with nodeAtOffset, parseSlice, etc.
doc.zones;  // Zone[] — internal, treat as opaque
doc.source; // string — the source text this snapshot corresponds to
```

---

## API

### `createIncrementalStructural(source)`

```ts
const createIncrementalStructural: (
    source: StructuralSource,
) => IncrementalStructural;
```

Creates an incremental parser from any object with a `structural` method — typically a `Parser` returned by `createParser(...)`. No configuration duplication needed: the incremental parser delegates to the source's `structural` method.

#### `StructuralSource`

```ts
interface StructuralSource {
    structural(text: string, options?: StructuralParseOptions): StructuralNode[];
}
```

`createParser(...)` satisfies this interface.

### `parse(source)`

```ts
(source: string) => IncrementalDocument
```

Full structural parse with position tracking. Equivalent to `parseStructural(source, { handlers, trackPositions: true })` but returns an `IncrementalDocument` that carries zone metadata.

### `update(doc, edit, newSource)`

```ts
(doc: IncrementalDocument, edit: Edit, newSource: string) => IncrementalDocument
```

Update a previously parsed document after an edit. The caller must provide the new source text — the parser does not apply the edit itself (same convention as tree-sitter).

### `Edit`

```ts
interface Edit {
    startOffset: number;    // in the OLD source (inclusive)
    oldEndOffset: number;   // in the OLD source (exclusive)
    newText: string;        // replacement text (empty for delete)
}
```

### `IncrementalDocument`

```ts
interface IncrementalDocument {
    readonly source: string;
    readonly tree: readonly StructuralNode[];
    readonly zones: readonly Zone[];
}
```

- `tree` — identical type to `parseStructural` output
- `zones` — internal zone metadata; treat as opaque
- `source` — the source text this snapshot corresponds to

---

## Full pipeline example

```ts
import {
    createIncrementalStructural,
    createSimpleInlineHandlers,
    createSimpleRawHandlers,
    buildPositionTracker,
} from "yume-dsl-rich-text";
import { parseSlice, nodeAtOffset } from "yume-dsl-token-walker";

// ── Factory (once) ──
const parser = createParser({
    handlers: {
        ...createSimpleInlineHandlers(["bold", "italic"]),
        ...createSimpleRawHandlers(["code"]),
    },
});

const inc = createIncrementalStructural(parser);

// ── Initial parse ──
let fullText = loadDocument();
let doc = inc.parse(fullText);

// ── User edits ──
const editOffset = 500;
fullText = applyEdit(fullText, editOffset, "old", "new");

doc = inc.update(doc, {
    startOffset: editOffset,
    oldEndOffset: editOffset + 3,
    newText: "new",
}, fullText);

// ── Downstream: locate + slice ──
const tracker = buildPositionTracker(fullText);
const hit = nodeAtOffset(doc.tree, editOffset);
if (hit?.position) {
    const tokens = parseSlice(fullText, hit.position, parser, tracker);
    // tokens have correct offset/line/column
}
```

---

## Performance context

Measured on ~200 KB (210K chars, 2562 tokens, 1281 real tag nodes).
Environment: HiSilicon TaiShan-v110 (Kunpeng 920) 24-core aarch64 / 32 GB / Node v24.14.0.

| Step | Time | Notes |
|------|------|-------|
| Full `parseRichText` | ~1382 ms | Full handler pipeline |
| Full `parseStructural` + tracking | ~40.9 ms | ~35x faster than parseRichText |
| `nodeAtOffset` (locate) | ~0.14 ms | Traverse structural tree |
| `parseSlice` (36-char node) | ~0.025 ms | Parse only the changed region |

The incremental pipeline (`parseStructural` + `nodeAtOffset` + `parseSlice`) delivers **~8000x** speedup over full `parseRichText` for per-keystroke updates. See [Source Position Tracking](en-Source-Position-Tracking#incremental-parsing-in-practice-how-fast-is-parseslice) for the full benchmark analysis.

---

## Current status and roadmap

### Current (`update` delegates to full reparse)

`update` currently delegates to `parse` internally — it always produces a correct result, but does not yet skip unchanged regions.

**Why:** The structural parser has unbounded forward coupling. `findBlockClose` scans forward through nested raw/block/inline tags to find `*end$$`. A degraded tag's closer-scan can traverse arbitrarily far, crossing what appear to be independent zone boundaries. This means no zone boundary from the old document is a proven-safe split point for the new document.

### Next step: parser-level safe-offset tracking

The correct incremental optimization requires the parser to emit **verified depth-0 offsets** during scanning — positions where the scanner is provably at top level with no open tags. These become the only trustworthy split points.

Implementation sketch:
1. In `parseNodes`, after completing each top-level node (text flush, tag close, or degradation), record the current offset in a `safeOffsets: number[]` array
2. `IncrementalDocument` stores these safe offsets alongside zones
3. `update` finds the latest safe offset before the edit, verifies the source hasn't changed before it, and reparses from there

This is parser-internal work that does not affect the public API. When it lands, `update` will automatically become faster without consumer code changes.

### The API is stable now

The `IncrementalStructural` interface, `IncrementalDocument`, `Edit`, and `Zone` types are final. Adopt the API now — the optimization will be a transparent speedup behind the same interface.
