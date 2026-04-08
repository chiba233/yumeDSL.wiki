# Incremental Parsing

[Performance](en-Performance) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

`parseStructural(...)` is already fast, but in editor workflows you often want to avoid a full-document scan on every
keystroke. The page documents the incremental structural cache API added to `yume-dsl-rich-text`.

> ⚠️ **Experimental API**
>
> `createIncrementalSession(...)`, `parseIncremental(...)`, `updateIncremental(...)`, and `tryUpdateIncremental(...)`
> are currently experimental.
> Semantics and performance heuristics may continue to evolve in minor releases. Keep a "fallback to full rebuild"
> path in production integrations.

The incremental API maintains:

- `tree`: a `StructuralNode[]` parsed with `trackPositions: true`
- `zones`: a `Zone[]` built from that tree via `buildZones(...)`

It does not attempt tree-sitter style node reuse. Instead, it reparses a dirty range and reuses untouched zones.

## When To Use

- You re-run structural parsing per keystroke on large documents (tens of KB+).
- You need a stable `StructuralNode[]` + `Zone[]` cache to power highlighting, outline, lint, and incremental pipelines.
- You want to pair structural caching with `yume-dsl-token-walker`'s `parseSlice(...)` for re-parsing only the touched
  region into `TextToken[]`.

If you only need substring parsing of a known region, `parseSlice(...)` alone is often enough.

---

## Quick Start (Editor Integration)

Recommended usage: create a session via `createIncrementalSession(...)` and call `session.applyEdit(...)` per edit.
This keeps correctness as the hard guarantee while still taking incremental fast paths when they are beneficial.

```ts
import { createParser } from "yume-dsl-rich-text";
import { createIncrementalSession } from "yume-dsl-rich-text";

const handlers = {/* ... */};
const dsl = createParser({ handlers });

const session = createIncrementalSession(
  initialText,
  { handlers },
  {
    strategy: "auto",
    maxEditRatioForIncremental: 0.2,
    sampleWindowSize: 24,
    minSamplesForAdaptation: 6,
    maxFallbackRate: 0.35,
    switchToFullMultiplier: 1.1,
    fullPreferenceCooldownEdits: 12,
  },
);

function onEdit(startOffset: number, oldEndOffset: number, newText: string, newSource: string) {
  const result = session.applyEdit({ startOffset, oldEndOffset, newText }, newSource);
  const doc = result.doc;
  // result.mode: "incremental" | "full-fallback"
  // result.fallbackReason: present only for full-fallback
}
```

### If `newSource` Is Not Available

The incremental API requires `newSource` (full updated text). If only `(startOffset, oldEndOffset, newText)` is available,
build `newSource` on the caller side:

```ts
function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
  return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

const previous = session.getDocument();
const newSource = applyEdit(previous.source, startOffset, oldEndOffset, newText);
const result = session.applyEdit({ startOffset, oldEndOffset, newText }, newSource);
```

## API Overview

```ts
import {
  createIncrementalSession,
  parseIncremental,
  updateIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";
```

| API | Recommended | Purpose |
|-----|-------------|---------|
| `createIncrementalSession(source, options?, sessionOptions?)` | **recommended default** | Safe session API (`applyEdit` auto-fallback + adaptive strategy) |
| `parseIncremental(source, options?)` | required | Build initial snapshot (`source`/`tree`/`zones`/`parseOptions`) |
| `tryUpdateIncremental(doc, edit, newSource, options?)` | advanced / experimental | Exception-free low-level update: `{ok:true,value}` or `{ok:false,error}` |
| `updateIncremental(doc, edit, newSource, options?)` | advanced / experimental | Throwing low-level update, useful with a centralized exception boundary |

Notes:

- `trackPositions` is forced on internally for incremental updates.
- `edit.startOffset` / `edit.oldEndOffset` are offsets into the old text (`doc.source`), and `oldEndOffset` is exclusive.
- `newSource` must be the full updated text (the API does not apply edits).
- `sessionOptions.strategy` supports `"auto"` (default), `"incremental-only"`, and `"full-only"`.

## Result Handling (Session API)

`session.applyEdit(...)` returns a safe result object and does not require a try/catch boundary.

```ts
const result = session.applyEdit(edit, newSource);
if (result.mode === "full-fallback") {
  console.log(result.fallbackReason);
}
```

Common `fallbackReason` values:

- `INVALID_EDIT_RANGE`: offsets are invalid against `doc.source` (negative, inverted, or out of bounds).
- `NEW_SOURCE_LENGTH_MISMATCH`: `newSource.length` does not match applying the edit delta to the previous source.
- `EDIT_TEXT_MISMATCH`: `edit.newText` does not match `newSource` at `edit.startOffset`.
- `UNKNOWN`: unexpected error (bugs or external exceptions).
- `AUTO_LARGE_EDIT`: auto strategy detected a too-large edit ratio.
- `AUTO_COOLDOWN`: auto strategy is temporarily full-preferred.
- `FULL_ONLY_STRATEGY`: full rebuild forced by `strategy: "full-only"`.

## Batched Edits (IME / Formatting / Collaboration)

The API is designed for "one edit per call". For a batch of edits, common approaches are:

1. Apply edits sequentially via `session.applyEdit(...)`, in the same order used to build the final `newSource`.
2. Merge patches into a single large edit in the editor layer, then call once.

Approach 1 is usually easier to debug.

## Pairing With `parseSlice` (Token Walker)

A common editor pipeline is "structural cache for region selection, token-walker for local tokenization":

1. Keep `doc.tree` / `doc.zones` updated with `session.applyEdit(...)`.
2. Use a structural query (for example `nodeAtOffset` / `enclosingNode` from `yume-dsl-token-walker`) to select a region.
3. Call `parseSlice(fullText, node.position, dsl, tracker)` to re-parse only that region into `TextToken[]`.

## Performance Tips

The implementation keeps plain data object semantics. Zones strictly to the right of the dirty range are deep-copied and
position-shifted.

Practical tips:

- Very large document + frequent head-of-file edits: a full `parseIncremental(...)` rebuild can be faster.
- Large document + localized edits + only local tokens needed: pairing with `parseSlice(...)` usually gives the best ROI.
- Treat options as immutable. `parseIncremental(...)` stores a shallow snapshot as `doc.parseOptions`.

## Pitfalls

- `oldEndOffset` is exclusive.
- Offsets are JavaScript string offsets (UTF-16 code units).
- `edit.newText` must match `newSource` at `startOffset`, otherwise `EDIT_TEXT_MISMATCH` is returned.
- Raw/block forms depend on real newlines. `"\\n"` is not the same as `"\n"`.

## Boundary Rules (`updateIncremental`)

Incremental update is zone-bounded, not an arbitrary window reparse. Current behavior:

1. **Initial dirty range (zone-level):**
   - If the edit overlaps existing zones: start with "overlap range + one zone on the left + one zone on the right".
   - If the edit is a pure insertion with no overlap: start from the two neighbor zones around the insertion point.
2. **Fixed left boundary:**
   - The left side is a one-zone lookbehind and does not keep expanding left.
   - If your edit can invalidate parse state further left, fall back to full rebuild.
3. **Right-boundary stabilization:**
   - Reparse the dirty window; if reparsed end offset does not match current dirty-window end offset, expand right by one zone.
   - Repeat until stable or EOF.
4. **Expansion budget guard:**
   - The loop tracks cumulative reparsed bytes; once the budget is exceeded, it automatically falls back to full
     `parseIncremental(...)` rebuild to avoid pathological repeated expansion.
5. **Malformed-snapshot fallback:**
   - If the input snapshot is unsafe (for example empty zones or broken tail coverage), update falls back to full rebuild.

Practical integration rule: use `createIncrementalSession(...)` by default; reserve low-level APIs for advanced tuning.

## Exports

```ts
import {
  createIncrementalSession,
  parseIncremental,
  updateIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";

import type {
  IncrementalDocument,
  IncrementalEdit,
  IncrementalParseOptions,
  IncrementalSession,
  IncrementalSessionOptions,
  IncrementalSessionApplyMode,
  IncrementalSessionApplyResult,
  IncrementalSessionFallbackReason,
  IncrementalSessionStrategy,
  IncrementalUpdateErrorCode,
  IncrementalUpdateError,
  IncrementalUpdateResult,
} from "yume-dsl-rich-text";
```
