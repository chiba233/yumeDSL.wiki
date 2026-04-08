# Incremental Parsing

[Performance](en-Performance) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

`parseStructural(...)` is already fast, but in editor workflows you often want to avoid a full-document scan on every
keystroke. This page documents the incremental structural cache API added to `yume-dsl-rich-text`.

The incremental API maintains:

- `tree`: a `StructuralNode[]` parsed with `trackPositions: true`
- `zones`: a `Zone[]` built from that tree via `buildZones(...)`

It does not attempt tree-sitter style node reuse. Instead, it reparses a dirty range and reuses untouched zones.

## When To Use This

- You re-run structural parsing per keystroke on large documents (tens of KB+).
- You need a stable `StructuralNode[]` + `Zone[]` cache to power highlighting, outline, lint, and incremental pipelines.
- You want to pair structural caching with `yume-dsl-token-walker`'s `parseSlice(...)` for re-parsing only the touched
  region into `TextToken[]`.

If you only need substring parsing of a known region, `parseSlice(...)` alone is often enough.

## Mental Model

The cache is zone-based, not node-reuse-based:

- A `Zone` is a contiguous segment of the source with a list of top-level `StructuralNode`s that cover that segment.
- Zones are built from the top-level structural tree via `buildZones(...)`.
- Zone breaker rule: each `raw` / `block` node becomes its own zone.
- Zone merge rule: adjacent `text` / `escape` / `separator` / `inline` nodes are grouped into one zone.
- Incremental update reparses only a slice of `newSource` that is believed to be "dirty", then stitches:
  - untouched left zones (reused by reference)
  - newly parsed dirty zones
  - untouched right zones (position-shifted and deep-copied)

The public contract is correctness: `updateIncremental(...)` aims to match a full `parseStructural(newSource, {trackPositions:true})`
result, subject to documented boundary assumptions.

## How `updateIncremental(...)` Works

The update pipeline is deterministic and has four stages:

1. Validate edit consistency. Offsets must be valid against `doc.source`, `newSource.length` must match the edit delta,
   and `edit.newText` must match the corresponding slice in `newSource`.
2. Choose an initial dirty range by zone overlap. It finds zones that intersect
   `[edit.startOffset, edit.oldEndOffset)`, then includes a one-zone lookbehind and a one-zone lookahead. If no overlap
   exists, it treats the edit as insertion between zones and dirties the adjacent zones.
3. Reparse dirty slice and stabilize the right boundary. It parses `newSource.slice(dirtyStartNew, dirtyEndNew)` with
   a tracker built from `newSource` and `baseOffset=dirtyStartNew`, then rebuilds zones. If the reparsed content does
   not fully "cover" the expected right boundary, it expands dirty range rightward by one zone and retries until stable
   (or EOF).
4. Stitch zones. Left zones are reused by reference, dirty zones are rebuilt, right zones are deep-copied and their
   `position` is shifted by delta.

### Dirty Range Examples

Common cases look like:

- Replace inside a zone: overlap exists, so dirty range includes that zone plus one neighbor on each side.
- Insert at a zone boundary: overlap is empty (insertion), so dirty range chooses the zones immediately around the insert.
- Insert at offset 0: insertionIndex becomes 0, dirty range includes zone 0 to make sure the newly inserted prefix is
  parsed into the first zone.

The algorithm is conservative on purpose: the extra neighbor zones reduce boundary bugs at the cost of some extra parsing.

## Boundary Rules And Fallbacks

The algorithm relies on a few explicit assumptions. When a case violates them, a full rebuild is safer and often cheaper
than trying to be clever.

### Left Boundary

Left boundary expansion is fixed to a one-zone buffer. If an edit can invalidate parsing state further left than one zone,
prefer a full rebuild:

```ts
doc = parseIncremental(newSource, doc.parseOptions);
```

Examples that can invalidate more than one zone depend on grammar and zone layout, but include edits that change how a later
close-tag matches an earlier open-tag across multiple zones.

### Multi-Edit Transactions

The API is designed for "one edit per call". If an editor produces a batch (for example IME composition, formatting, or
collaboration merges), apply them sequentially in the same order used to build the final `newSource`.

If there is only a final `newSource` and a list of patches, consider building a single merged edit in the editor layer
and calling `updateIncremental(...)` once.

### Zone Coverage Tail Gaps

Normal parser output produces zones that cover the whole source without gaps. To defend against malformed snapshots,
`updateIncremental(...)` falls back to `parseIncremental(...)` when `edit.startOffset` or `edit.oldEndOffset` is to the
right of `doc.zones[doc.zones.length - 1].endOffset`.

## Exports

```ts
import {
  parseIncremental,
  updateIncremental,
} from "yume-dsl-rich-text";

import type {
  IncrementalDocument,
  IncrementalEdit,
  IncrementalParseOptions,
} from "yume-dsl-rich-text";
```

### `parseIncremental(source, options?)`

```ts
function parseIncremental(
  source: string,
  options?: IncrementalParseOptions,
): IncrementalDocument;
```

Builds a fresh incremental document snapshot:

- Parses structural tree with `trackPositions: true` (forced internally).
- Builds `zones` via `buildZones(tree)`.
- Stores `parseOptions` so `updateIncremental(...)` can reuse them by default.

### `updateIncremental(doc, edit, newSource, options?)`

```ts
function updateIncremental(
  doc: IncrementalDocument,
  edit: IncrementalEdit,
  newSource: string,
  options?: IncrementalParseOptions,
): IncrementalDocument;
```

Applies a single edit to an existing snapshot:

- `edit.startOffset` / `edit.oldEndOffset` are offsets into `doc.source` (old text).
- `newSource` is the full updated text (the editor already has it; this API does not re-apply the edit).
- Internally it reparses a conservative dirty range (overlap zone(s) plus one neighbor on each side).
- If reparsing changes the right boundary, the dirty range expands rightward until stable or EOF.
- Left boundary expansion is currently fixed (one-zone buffer from `findDirtyRange(...)`).
- Zones strictly after the dirty range are position-shifted by recursive deep-copy and then re-used.

`updateIncremental(...)` currently assumes a single edit per call. For multi-edit transactions, call it repeatedly in
the order the edits were applied (or build your own batch edit abstraction on top).

#### Error Handling

`updateIncremental(...)` validates that `edit` and `newSource` are consistent and will throw an
`IncrementalUpdateError` on failure (a normal `Error` with an extra `code` field).

If you want to avoid exceptions in editor code, use `tryUpdateIncremental(...)`:

```ts
import { tryUpdateIncremental } from "yume-dsl-rich-text";

const result = tryUpdateIncremental(doc, edit, newSource);
if (!result.ok) {
  // result.error.code:
  // - "INVALID_EDIT_RANGE"
  // - "NEW_SOURCE_LENGTH_MISMATCH"
  // - "EDIT_TEXT_MISMATCH"
  // - "UNKNOWN"
} else {
  doc = result.value;
}
```

Code meanings:

- `INVALID_EDIT_RANGE`: offsets are invalid against `doc.source` (negative, inverted, or out of bounds).
- `NEW_SOURCE_LENGTH_MISMATCH`: `newSource.length` does not match applying the edit delta to the previous source.
- `EDIT_TEXT_MISMATCH`: `edit.newText` does not match `newSource` at `edit.startOffset`.
- `UNKNOWN`: unexpected error (bugs or external exceptions).

#### Performance Notes

For deterministic plain-object semantics, zones strictly to the right of the dirty range are reprojected by recursive
deep-copy (`shiftZone` -> `shiftNode`):

- No `Proxy` objects are returned.
- `position` fields are fully materialized during `updateIncremental(...)`.
- Updates near the beginning of very large documents may still pay O(right-side subtree size) copying cost.

If the workload is dominated by head-of-file edits on very large documents, consider a higher-level strategy:

- Prefer `tryUpdateIncremental(...)` for the common path.
- If edits are consistently near the beginning and the document is huge, it can be faster to rebuild from scratch than to
  deep-copy most of the tree.

### Types

```ts
type IncrementalParseOptions = Omit<StructuralParseOptions, "trackPositions" | "baseOffset" | "tracker">;

interface IncrementalEdit {
  startOffset: number;
  oldEndOffset: number; // exclusive; based on old source
  newText: string;
}

interface IncrementalDocument {
  source: string;
  zones: Zone[];
  tree: StructuralNode[];
  parseOptions?: IncrementalParseOptions;
}
```

## Example: Editor Update Loop

```ts
import { createParser } from "yume-dsl-rich-text";
import {
  parseIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";

const handlers = {/* ... */};
const parser = createParser({ handlers });

// Use the same structural gating config your runtime parser uses.
let doc = parseIncremental(initialText, { handlers });

function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
  return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

function onEdit(startOffset: number, oldEndOffset: number, newText: string) {
  const newSource = applyEdit(doc.source, startOffset, oldEndOffset, newText);

  const result = tryUpdateIncremental(
    doc,
    { startOffset, oldEndOffset, newText },
    newSource,
  );

  if (!result.ok) {
    // Recommended fallback: rebuild the snapshot from scratch.
    // (Common causes: passing an inconsistent edit/newSource pair.)
    doc = parseIncremental(newSource, doc.parseOptions);
    return;
  }

  doc = result.value;
  // doc.tree / doc.zones are now updated and can drive highlighting / outline / lint.
}
```

Note: if you passed `options` into `parseIncremental(...)`, `updateIncremental(...)` will reuse `doc.parseOptions` by
default.

## Pairing With `parseSlice` (Token Walker)

The common editor pipeline is:

1. Keep `doc.tree` (structural) updated with `updateIncremental(...)` or `tryUpdateIncremental(...)`.
2. Use a structural query (e.g. `nodeAtOffset` / `enclosingNode` from `yume-dsl-token-walker`) to find the region.
3. Call `parseSlice(fullText, node.position, parser, tracker)` to re-parse only that region into `TextToken[]`.

This keeps full re-renders and handler materialization limited to the touched area.
