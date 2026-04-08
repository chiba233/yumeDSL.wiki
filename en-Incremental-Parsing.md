# Incremental Parsing

[Performance](en-Performance) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

`parseStructural(...)` is already fast, but in editor workflows you often want to avoid a full-document scan on every
keystroke. This page documents the incremental structural cache API added to `yume-dsl-rich-text`.

This API incrementally maintains:

- `tree`: a `StructuralNode[]` parsed with `trackPositions: true`
- `zones`: a `Zone[]` built from that tree via `buildZones(...)`

It does not attempt tree-sitter style node reuse. Instead, it reparses a dirty range and reuses untouched zones.

## When To Use This

- You re-run structural parsing per keystroke on large documents (tens of KB+).
- You need a stable `StructuralNode[]` + `Zone[]` cache to power highlighting, outline, lint, and incremental pipelines.
- You want to pair structural caching with `yume-dsl-token-walker`'s `parseSlice(...)` for re-parsing only the touched
  region into `TextToken[]`.

If you only need substring parsing of a known region, `parseSlice(...)` alone is often enough.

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
- Zones strictly after the dirty range are re-used with lazy position projection (no recursive deep-copy at update time).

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

#### Performance Notes (Lazy Projection)

To keep per-keystroke updates cheap, zones strictly to the right of the dirty range are kept as-is and wrapped with a
lazy projector:

- The structural nodes are returned as `Proxy` objects.
- `position` (and nested `args` / `children`) are projected on-demand using the new document `tracker` and the edit
  delta.
- This makes `updateIncremental(...)` closer to O(dirty range size) for typical edits, at the cost of shifting work to
  later traversal of those right-side nodes.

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

1. Keep `doc.tree` (structural) updated with `updateIncremental(...)`.
2. Use a structural query (e.g. `nodeAtOffset` / `enclosingNode` from `yume-dsl-token-walker`) to find the region.
3. Call `parseSlice(fullText, node.position, parser, tracker)` to re-parse only that region into `TextToken[]`.

This keeps full re-renders and handler materialization limited to the touched area.
