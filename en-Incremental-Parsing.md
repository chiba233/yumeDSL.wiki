# Incremental Parsing

[Performance](en-Performance) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

`parseStructural(...)` is already fast, but in editor workflows you often want to avoid a full-document scan on every
keystroke. The page documents the incremental structural cache API added to `yume-dsl-rich-text`.

> 🚨🚨 **EXPERIMENTAL API (HIGH-CHANGE SURFACE)** 🚨🚨
>
> `createIncrementalSession(...)` and `parseIncremental(...)`
> are experimental. Minor releases may change signatures/behavior/heuristics.
>
> Production rule: always keep a verified **full-rebuild fallback** path.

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

// 1) Optional: build an initial snapshot once (first-frame cache/debug/baseline persistence)
const initialDoc = parseIncremental(initialText, { handlers });

// 2) Recommended: use session for subsequent edits
const session = createIncrementalSession(
  initialDoc.source,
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

## Latest Version (1.2.3) — Copy/Paste Usage

Use this pattern directly:

1) **Recommended (session-first)**

```ts
const session = createIncrementalSession(initialSource, { handlers });
const result = session.applyEdit({ startOffset, oldEndOffset, newText }, newSource);
const doc = result.doc;
```

In `1.2.3`, low-level updater exports are removed from public surface; use session API.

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
} from "yume-dsl-rich-text";
```

### Exact signatures in current release (1.2.3)

```ts
parseIncremental(
  source: string,
  options?: IncrementalParseOptions,
): IncrementalDocument

createIncrementalSession(
  source: string,
  options?: IncrementalParseOptions,
  sessionOptions?: IncrementalSessionOptions,
): {
  getDocument: () => IncrementalDocument;
  applyEdit: (
    edit: IncrementalEdit,
    newSource: string,
    options?: IncrementalParseOptions,
  ) => {
    doc: IncrementalDocument;
    mode: "incremental" | "full-fallback";
    fallbackReason?:
      | "INVALID_EDIT_RANGE"
      | "NEW_SOURCE_LENGTH_MISMATCH"
      | "EDIT_TEXT_MISMATCH"
      | "UNKNOWN"
      | "INTERNAL_FULL_REBUILD"
      | "FULL_ONLY_STRATEGY"
      | "AUTO_COOLDOWN"
      | "AUTO_LARGE_EDIT";
  };
  rebuild: (newSource: string, options?: IncrementalParseOptions) => IncrementalDocument;
}
```

| API | Recommended | Purpose |
|-----|-------------|---------|
| `createIncrementalSession(source, options?, sessionOptions?)` | **recommended default** | Safe session API (`applyEdit` auto-fallback + adaptive strategy) |
| `parseIncremental(source, options?)` | required | Build initial snapshot (`source`/`tree`/`zones`/`parseOptions`) |

Notes:

- `trackPositions` is forced on internally for incremental updates.
- `edit.startOffset` / `edit.oldEndOffset` are offsets into the old text (`doc.source`), and `oldEndOffset` is exclusive.
- `newSource` must be the full updated text (the API does not apply edits).
- `sessionOptions.strategy` supports `"auto"` (default), `"incremental-only"`, and `"full-only"`.

## `parseIncremental(...)` Contract (what you can rely on)

`parseIncremental(source, options?)` is the snapshot initializer for incremental workflows.

```ts
const doc = parseIncremental(source, options);
```

`doc` guarantees:

- `doc.source` is exactly the input `source`.
- `doc.tree` is structural parse output with `trackPositions` forced on.
- `doc.zones` is built from `doc.tree` via `buildZones(...)`.
- Every node used by zones carries source positions (offset/line/column) relative to `doc.source`.

`options` behavior:

- `trackPositions` is ignored/overridden to `true` on this path.
- `options` are captured into an internal snapshot (`handlers` plain object/array fields are cloned recursively).
- Reuse compatibility is checked by internal option fingerprinting on effective parser behavior (syntax/forms/handler function identities).
- Re-passing a new `options` object with behavior-equivalent values does not force full rebuild.
- When `options` are provided to `applyEdit(...)`, the session still captures and carries that snapshot forward.

Use pattern:

1. Call `parseIncremental(...)` once for initial snapshot.
2. Keep the returned `doc` as your source-of-truth cache.
3. Use `createIncrementalSession(...).applyEdit(...)` to advance that cache safely per edit.

## Version Differences (incremental API)

| Version | What changed | Integration impact |
|---|---|---|
| `1.2.0` | Introduced `parseIncremental` plus low-level update helpers | Incremental structural cache API first appeared |
| `1.2.1` | Added `createIncrementalSession(...)` + adaptive auto strategy (`mode`/`fallbackReason`) | Session-first integration became recommended |
| `1.2.2` | Added right-reuse seam probe, option fingerprint checks, and internal rebuild accounting path | Behavior became safer but more conservative internally |
| `1.2.3` | Removed low-level updater exports from public surface (`updateIncremental` / `tryUpdateIncremental`); trimmed session-only type exports (`IncrementalSession`, `IncrementalSessionApplyMode`, `IncrementalSessionApplyResult`, `IncrementalSessionFallbackReason`, `IncrementalSessionStrategy`); moved options fingerprint (`optionsFingerprint`) to internal non-public state | Public integration is session-first; call sites rely on inference from `createIncrementalSession(...)` return values instead of importing session-only type aliases, and no longer consume any fingerprint field from `IncrementalDocument` |

If you are on older docs or examples, always match usage to your installed package version.

## `createIncrementalSession` Semantics

`createIncrementalSession(...)` returns a closure-based state container. It keeps one mutable `currentDoc`
internally and exposes:

- `getDocument()`: read current snapshot
- `applyEdit(edit, newSource, options?)`: apply one edit and advance the internal snapshot
- `rebuild(newSource, options?)`: force full rebuild and replace internal snapshot

This means callers do not need to manually thread `doc` through each edit.

### Strategy behavior

- `strategy: "incremental-only"`:
  - always attempts low-level incremental update first
  - falls back to full rebuild only when low-level update fails
- `strategy: "full-only"`:
  - always full rebuild
  - `fallbackReason` is `FULL_ONLY_STRATEGY`
- `strategy: "auto"` (default):
  - may force full rebuild for large edits
  - may enter a temporary full-preferred cooldown window
  - otherwise attempts incremental update first

### `applyEdit` decision flow

```mermaid
flowchart TD
  A[applyEdit edit newSource] --> B{strategy}
  B -->|full-only| C[full rebuild]
  C --> C1[result mode full-fallback reason FULL_ONLY_STRATEGY]

  B -->|auto or incremental-only| D{auto and editRatio > maxEditRatioForIncremental}
  D -->|yes| E[full rebuild]
  E --> E1[result mode full-fallback reason AUTO_LARGE_EDIT]
  D -->|no| F{auto and in full-preferred cooldown}
  F -->|yes| G[full rebuild]
  G --> G1[result mode full-fallback reason AUTO_COOLDOWN]
  F -->|no| H[incremental update attempt]

  H -->|ok| I[update currentDoc]
  I --> I1[result mode incremental]
  H -->|error| J[full rebuild]
  J --> J1[result mode full-fallback reason error.code]
```

### Auto-policy defaults

| Option | Default | Effect |
|--------|---------|--------|
| `maxEditRatioForIncremental` | `0.2` | If `max(replacedLen, insertedLen) / previousSourceLen` is larger, force full rebuild (`AUTO_LARGE_EDIT`) |
| `sampleWindowSize` | `24` | Number of recent samples kept for adaptation |
| `minSamplesForAdaptation` | `6` | Minimum samples before adaptation is allowed |
| `maxFallbackRate` | `0.35` | If fallback rate in window exceeds this, switch to full-preferred cooldown |
| `switchToFullMultiplier` | `1.1` | If avg incremental time is greater than `avg full time * multiplier`, switch to full-preferred cooldown |
| `fullPreferenceCooldownEdits` | `12` | Number of edits to stay in full-preferred cooldown (`AUTO_COOLDOWN`) |

### Fallback reason mapping

- Validation / consistency failures from low-level update:
  - `INVALID_EDIT_RANGE`
  - `NEW_SOURCE_LENGTH_MISMATCH`
  - `EDIT_TEXT_MISMATCH`
  - `UNKNOWN`
- Strategy-driven fallback:
  - `AUTO_LARGE_EDIT`
  - `AUTO_COOLDOWN`
  - `FULL_ONLY_STRATEGY`
  - `INTERNAL_FULL_REBUILD`

### Internal rebuild accounting (auto strategy)

Internal incremental update may choose a full `parseIncremental(...)` rebuild on guarded paths
(for example probe rejection, option-fingerprint mismatch, malformed snapshot, or expansion-budget guard).

`session.applyEdit(...)` returns `mode: "full-fallback"` with `fallbackReason: "INTERNAL_FULL_REBUILD"` for these calls.
This keeps external telemetry/benchmarking aligned with actual work done.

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
- `INTERNAL_FULL_REBUILD`: guarded incremental path escalated to full rebuild internally.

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
- Treat options as immutable. `parseIncremental(...)` stores an internal snapshot as `doc.parseOptions`.

## Pitfalls

- `oldEndOffset` is exclusive.
- Offsets are JavaScript string offsets (UTF-16 code units).
- `edit.newText` must match `newSource` at `startOffset`, otherwise `EDIT_TEXT_MISMATCH` is returned.
- Raw/block forms depend on real newlines. `"\\n"` is not the same as `"\n"`.

## Boundary Rules (internal updater)

Incremental update is zone-bounded, not an arbitrary window reparse. Current behavior:

1. **Initial dirty range (zone-level):**
   - If the edit overlaps existing zones: start with "overlap range + one zone on the left + one zone on the right".
   - If the edit is a pure insertion with no overlap: start from insertion neighbors with a one-zone left lookbehind.
2. **Right-boundary stabilization:**
   - Reparse the dirty window; if reparsed end offset does not match current dirty-window end offset, expand right by one zone.
   - Repeat until stable or EOF.
3. **Right-seam probe for reuse:**
   - Right-side zone reuse requires seam probe validation.
   - Probe mismatch falls back to full rebuild.
4. **Expansion budget guard:**
   - The loop tracks cumulative reparsed bytes; once the budget is exceeded, it automatically falls back to full
     `parseIncremental(...)` rebuild to avoid pathological repeated expansion.
5. **Malformed-snapshot fallback:**
   - If the input snapshot is unsafe (for example empty zones or broken tail coverage), update falls back to full rebuild.

Practical integration rule: use `createIncrementalSession(...)` as the public integration path.

## Exports

```ts
import {
  createIncrementalSession,
  parseIncremental,
} from "yume-dsl-rich-text";

import type {
  IncrementalDocument,
  IncrementalEdit,
  IncrementalParseOptions,
  IncrementalSessionOptions,
} from "yume-dsl-rich-text";
```

## Type Reference

Only a minimal set of incremental types are exported from the public surface. The rest are designed to be inferred from
`createIncrementalSession(...)` return types to keep the API surface small while preserving type safety.

In practice, session return values are inferred automatically from `createIncrementalSession(...)`, so you rarely need to
declare any additional named session types.

### `IncrementalEdit`

One edit against the previous snapshot text (`doc.source`):

```ts
export interface IncrementalEdit {
  startOffset: number;
  oldEndOffset: number; // exclusive, in old source offsets
  newText: string;
}
```

Notes:

- `startOffset` / `oldEndOffset` are offsets into the *old* text (`session.getDocument().source`).
- `newText` must match `newSource.slice(startOffset, startOffset + newText.length)` for `applyEdit(...)` to accept it.

### `IncrementalDocument`

The cached structural snapshot:

```ts
export interface IncrementalDocument {
  source: string;
  zones: Zone[];
  tree: StructuralNode[];
  parseOptions?: IncrementalParseOptions;
}
```

Field semantics:

- `source`: the full text backing this snapshot.
- `tree`: the top-level `StructuralNode[]` with positions enabled (forced internally).
- `zones`: contiguous groups of `tree` built by `buildZones(tree)`.
- `parseOptions`: the internal parse-options snapshot carried forward across updates.
- Option-compatibility fingerprint is maintained internally as non-public state.

### `IncrementalParseOptions`

The options type accepted by `parseIncremental(...)` / `createIncrementalSession(...)` / `session.applyEdit(...)`:

```ts
export type IncrementalParseOptions = Omit<
  StructuralParseOptions,
  "trackPositions" | "baseOffset" | "tracker"
>;
```

Key implications:

- `trackPositions` is always forced on for incremental paths (cannot be disabled here).
- `baseOffset` / `tracker` are internal to incremental update slicing and are not caller-provided.
- Keep `handlers` reference stable across edits to improve incremental reuse.

### Session object

`createIncrementalSession(...)` returns a correctness-first session object that keeps an internal snapshot and exposes:

- `getDocument(): IncrementalDocument` — read current snapshot.
- `applyEdit(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)` — apply one edit and advance.
- `rebuild(newSource: string, options?: IncrementalParseOptions): IncrementalDocument` — force a full rebuild.

Notes:

- `applyEdit(...)` returns a structured result (`doc`, `mode`, optional `fallbackReason`) instead of throwing on normal validation mismatches.
- `rebuild(...)` force-replaces the snapshot via full `parseIncremental(...)`.

### `applyEdit` mode values

`result.mode` is a string with these meanings:

- `"incremental"`: the session advanced through incremental path.
- `"full-fallback"`: the session rebuilt from `newSource` on this call.

### `strategy` values

`sessionOptions.strategy` is a string:

- `"auto"`: adaptive policy (may choose full rebuild for large edits or cooldown windows).
- `"incremental-only"`: attempt incremental update first, fall back to full only on failure.
- `"full-only"`: always full rebuild.

### `fallbackReason` values

`result.fallbackReason` is present only when `mode === "full-fallback"`.

Common values:

- `INVALID_EDIT_RANGE`: offsets are invalid against old `doc.source`.
- `NEW_SOURCE_LENGTH_MISMATCH`: `newSource.length` does not match applying edit delta.
- `EDIT_TEXT_MISMATCH`: `edit.newText` does not match `newSource` at `startOffset`.
- `UNKNOWN`: unexpected error (bugs or external exceptions).
- `FULL_ONLY_STRATEGY`: forced by `strategy: "full-only"`.
- `AUTO_COOLDOWN`: auto strategy is temporarily full-preferred.
- `AUTO_LARGE_EDIT`: auto strategy detected a too-large edit ratio.
- `INTERNAL_FULL_REBUILD`: guarded incremental path escalated to full rebuild internally.

### `IncrementalSessionOptions`

```ts
export interface IncrementalSessionOptions {
  strategy?: "auto" | "incremental-only" | "full-only";
  sampleWindowSize?: number;
  minSamplesForAdaptation?: number;
  maxFallbackRate?: number;
  switchToFullMultiplier?: number;
  fullPreferenceCooldownEdits?: number;
  maxEditRatioForIncremental?: number;
}
```

These are the knobs used by the `"auto"` strategy; see the defaults table above for behavior.

### `applyEdit` result fields

`applyEdit(...)` returns an object with these fields:

- `doc`: the updated current snapshot after the call.
- `mode`: `"incremental"` or `"full-fallback"`.
- `fallbackReason`: present only when `mode === "full-fallback"`.
