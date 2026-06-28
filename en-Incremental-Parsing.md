# Incremental Parsing

[Performance](en-Performance) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

`parseStructural(...)` is already fast, but if you're building an editor, you really don't want to re-scan the entire
document on every keystroke. This page covers the incremental structural cache API in `yume-dsl-rich-text` — it lets you
reparse only the part that changed and reuse everything else.

> `createIncrementalSession(...)`, `parseIncremental(...)`, and `createIncrementalDirtyRange(...)` are stable public APIs.
> Incremental heuristics and performance strategies may continue to evolve, but the session-first contract, result
> fields, and full-rebuild fallback semantics are part of the stable integration surface.
> You should still pin versions in production and keep a verified full-rebuild fallback path.

Under the hood, the incremental API maintains:

- `tree`: a `StructuralNode[]` parsed with `trackPositions: true`
- `zones`: a `Zone[]` built from that tree via `buildZones(...)`

It doesn't try to do tree-sitter style node reuse. Instead, it reparses a dirty range and reuses the untouched zones on
either side.

## When To Use

- You're re-running structural parsing per keystroke on large documents (tens of KB+).
- You need a stable `StructuralNode[]` + `Zone[]` cache to power highlighting, outline, lint, and incremental pipelines.
- You want to pair structural caching with `yume-dsl-token-walker`'s `parseSlice(...)` for re-parsing only the touched
  region into `TextToken[]`.

If you only need substring parsing of a known region, `parseSlice(...)` alone is often enough.

---

## Quick Start

Copy this:

```ts
import {createIncrementalSession} from "yume-dsl-rich-text";

const handlers = {/* ... */};
const session = createIncrementalSession(initialSource, {handlers});

// on each edit
const result = session.applyEdit(
    {startOffset, oldEndOffset, newText},
    newSource,
);
render(result.doc.tree);
```

If you need partial refresh info, switch to `applyEditWithDiff`:

```ts
import {createIncrementalDirtyRange} from "yume-dsl-rich-text";

const result = session.applyEditWithDiff(
    {startOffset, oldEndOffset, newText},
    newSource,
    undefined,
    {maxMilliseconds: 4},
);

const {getRange, touches} = createIncrementalDirtyRange(result.diff);
const dirtyRange = getRange();
refreshChangedPanels(result.diff, dirtyRange);
render(result.doc.tree);
```

`touches(range)` is useful when your rendered tokens carry source offsets and you only want to mark or rerender the
tokens that overlap `diff.dirtySpanNew`.
No-op diffs never match. Zero-width dirty ranges only match half-open source ranges that actually contain the offset
(`startOffset <= offset < endOffset`).

If you don't have `newSource`, build it yourself:

```ts
const previous = session.getDocument();
const newSource =
    previous.source.slice(0, startOffset) +
    newText +
    previous.source.slice(oldEndOffset);
```

As of `1.2.3`, the low-level updater exports have been removed from the public surface — use the session API instead.

---

## Core Concepts

The whole API has just two roles:

### `parseIncremental(...)` — take an initial snapshot

Takes the full `source`, runs one structural parse, and returns a snapshot object `doc` (containing `source` / `tree` / `zones`).

It does **not** manage future edits — it only builds the starting state. Most of the time you don't need to call it directly; `createIncrementalSession` does it internally. Only call it when you explicitly want to own the initial snapshot as standalone data.

### `createIncrementalSession(...)` — a session that keeps accepting edits

Returns a closure-based state container. It keeps one mutable `currentDoc` internally (the latest `source` / `tree` / `zones`) and exposes four methods:

| Method | Purpose |
|--------|---------|
| `getDocument()` | Read the current snapshot (does not advance state) |
| `applyEdit(edit, newSource, options?)` | Advance to the next version, choosing incremental or full automatically |
| `applyEditWithDiff(edit, newSource, options?, diffOptions?)` | Same as above, but also returns a structural `diff` (supports per-call diff refinement override) |
| `rebuild(newSource, options?)` | Skip incremental reuse, force a full rebuild |

Both `applyEdit` and `applyEditWithDiff` **really advance** the session state. The latter is not a "peek without committing" API. If you want to inspect a diff without mutating your real session, do it on a separate temporary session.

### Which one to use

```
                       "I'm integrating incremental parsing"
                                    │
                  ┌─────────────────┼─────────────────┐
                  ▼                 ▼                  ▼
           First open?        Normal edit?        Don't trust cache /
                                    │             big config change?
                  │          ┌──────┴───────┐          │
                  ▼          ▼              ▼          ▼
        createIncremental   Need to know   Don't     session
        Session(...)        what changed?  need diff  .rebuild(...)
                                 │          │
                                 ▼          ▼
                          applyEdit      applyEdit
                          WithDiff         (...)
                            (...)
```

| You want to | Use this |
|-------------|----------|
| First load, create session | `createIncrementalSession(...)` |
| Each edit, advance cache | `session.applyEdit(...)` |
| Advance cache + get structural diff | `session.applyEditWithDiff(...)` |
| Force full rebuild | `session.rebuild(...)` |
| Read current snapshot (no advance) | `session.getDocument()` |
| Manually own initial snapshot (low-level) | `parseIncremental(...)` |

#### Why does `applyEdit` need both `edit` and `newSource`?

- `edit` tells the session **which region of the old document changed** — used to locate the dirty range for incremental work.
- `newSource` tells the session **what the full document looks like after the edit** — used for consistency validation and correctness.

Neither alone is sufficient: without `newSource` the session can't verify the final result; without `edit` it can't know where to focus.

---

## API Signatures (1.4.x)

```ts
import {
    createIncrementalDirtyRange,
    createIncrementalSession,
    parseIncremental,
} from "yume-dsl-rich-text";
```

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
    ) => IncrementalSessionApplyResult;
    applyEditWithDiff: (
        edit: IncrementalEdit,
        newSource: string,
        options?: IncrementalParseOptions,
        diffOptions?: IncrementalDiffRefinementOptions,
    ) => IncrementalSessionApplyWithDiffResult;
    rebuild: (newSource: string, options?: IncrementalParseOptions) => IncrementalDocument;
}

createIncrementalDirtyRange(
    diff: TokenDiffResult | null | undefined,
): {
    getRange: DirtyRangeGetter;
    touches: DirtyRangeTester;
}
```

| API | Recommended | Purpose |
|-----|-------------|---------|
| `createIncrementalSession(source, options?, sessionOptions?)` | **recommended default** | Safe session API (`applyEdit` auto-fallback + adaptive strategy) |
| `parseIncremental(source, options?)` | optional (low-level) | Build an initial snapshot manually |
| `createIncrementalDirtyRange(diff)` | optional helper | Convert a `TokenDiffResult` into source-range helpers for `dirtySpanNew` |

### Result type expansion

```ts
interface IncrementalSessionApplyResult {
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
}

interface IncrementalSessionApplyWithDiffResult extends IncrementalSessionApplyResult {
    diff: TokenDiffResult;
}

interface TokenDiffResult {
    isNoop: boolean;
    patches: Array<{
        kind: "insert" | "remove" | "replace";
        oldRange: { start: number; end: number };
        newRange: { start: number; end: number };
    }>;
    unchangedRanges: Array<{
        oldRange: { start: number; end: number };
        newRange: { start: number; end: number };
    }>;
    ops: Array<
        | {
        kind: "splice";
        path: Array<{ field: "root" | "children" | "args"; index: number }>;
        field: "root" | "children" | "args";
        oldRange: { start: number; end: number };
        newRange: { start: number; end: number };
        oldNodes: StructuralNode[];
        newNodes: StructuralNode[];
    }
        | {
        kind: "set-text" | "set-escape" | "set-raw-content";
        path: Array<{ field: "root" | "children" | "args"; index: number }>;
        oldValue: string;
        newValue: string;
    }
        | {
        kind: "set-implicit-inline-shorthand";
        path: Array<{ field: "root" | "children" | "args"; index: number }>;
        oldValue?: boolean;
        newValue?: boolean;
    }
    >;
    dirtySpanOld: { startOffset: number; endOffset: number };
    dirtySpanNew: { startOffset: number; endOffset: number };
}

type DirtyRangeGetter = () => SourceOffsetRange | null;
type DirtyRangeTester = (range: SourceOffsetRange) => boolean;

interface SourceOffsetRange {
    startOffset: number;
    endOffset: number;
}
```

`diff` fields:

- `isNoop`: `true` when this edit produced no structural token changes (`patches` and `ops` are both empty).
- `patches`: top-level token-index patches (possibly multiple segments).
- `unchangedRanges`: top-level unchanged islands.
- `ops`: path-aware structural operations for nested `children` / `args` edits and scalar updates.
- `dirtySpanOld` / `dirtySpanNew`: source-coordinate dirty spans in old/new documents.

`createIncrementalDirtyRange(diff)` is a small closure helper around `dirtySpanNew`:

```ts
const {getRange, touches} = createIncrementalDirtyRange(result.diff);

const dirtyRange = getRange(); // SourceOffsetRange | null
const shouldMarkToken = token.position
    ? touches({
        startOffset: token.position.start.offset,
        endOffset: token.position.end.offset,
    })
    : true;
```

For no-op diffs, `getRange()` returns `null` and `touches(...)` always returns `false`. Zero-width dirty ranges are
treated as cursor-like positions, but they still follow half-open source-range semantics: a source range matches only
when `startOffset <= offset < endOffset`; ranges that merely end at that offset do not match.

If precise diff refinement cannot be completed internally, `applyEditWithDiff(...)` conservatively falls back to a
whole-tree replacement diff instead of leaving the session in a partially updated state.

Additionally, for very large documents that already took the full-fallback path, `applyEditWithDiff(...)` may choose
the conservative whole-tree diff route directly to avoid pathological deep-refinement cost.

---

## Strategy and Fallback

### Strategy selection

| Strategy | Behavior |
|----------|----------|
| `"auto"` (default) | May force full rebuild for large edits; may enter temporary full-preferred cooldown; otherwise attempts incremental first |
| `"incremental-only"` | Always attempts incremental update first; falls back to full only on failure |
| `"full-only"` | Always does a full rebuild; `fallbackReason` is `FULL_ONLY_STRATEGY` |

Strategy is set via the third parameter `sessionOptions` of `createIncrementalSession`:

```ts
// always full rebuild (debugging / baseline comparison)
const session = createIncrementalSession(source, {handlers}, {
    strategy: "full-only",
});

// always attempt incremental first, fall back only on failure
const session = createIncrementalSession(source, {handlers}, {
    strategy: "incremental-only",
});
```

All `sessionOptions` fields are optional — unspecified fields use their defaults. To tweak individual auto-strategy parameters, pass only the ones you want to override:

```ts
// auto strategy (default), but raise the large-edit threshold to 40%
const session = createIncrementalSession(source, {handlers}, {
    maxEditRatioForIncremental: 0.4,
});

// auto strategy, shorter cooldown window
const session = createIncrementalSession(source, {handlers}, {
    fullPreferenceCooldownEdits: 6,
});

// override multiple at once
const session = createIncrementalSession(source, {handlers}, {
    maxEditRatioForIncremental: 0.4,
    fullPreferenceCooldownEdits: 6,
    softZoneNodeCap: 128,
    diff: {
        refinementDepthCap: 64,
        maxComparedNodes: 20000,
        maxAnchorCandidates: 128,
        maxOps: 512,
        maxSubtreeNodes: 256,
        maxMilliseconds: 8,
    },
});

// one-call override for a hot path (does not mutate session defaults)
const withDiff = session.applyEditWithDiff(
    edit,
    newSource,
    undefined,
    {maxMilliseconds: 4, maxOps: 256},
);
```

### Auto-policy defaults

| Option | Default | Effect |
|--------|---------|--------|
| `maxEditRatioForIncremental` | `0.2` | If `max(replacedLen, insertedLen) / previousSourceLen` is larger, force full rebuild |
| `sampleWindowSize` | `24` | Number of recent samples kept for adaptation |
| `minSamplesForAdaptation` | `6` | Minimum samples before adaptation is allowed |
| `maxFallbackRate` | `0.35` | If fallback rate in window exceeds this, switch to full-preferred cooldown |
| `switchToFullMultiplier` | `1.1` | If avg incremental time > avg full time × multiplier, switch to full-preferred cooldown |
| `fullPreferenceCooldownEdits` | `12` | Number of edits to stay in full-preferred cooldown |
| `softZoneNodeCap` | `64` | Soft zone split cap for pure-inline / low-breaker documents; smaller values create finer zones, larger values widen dirty windows |
| `diff` | `undefined` | Session-level default diff refinement config. When omitted, diff uses internal defaults. |

### Diff refinement defaults (`sessionOptions.diff` / `diffOptions`)

- `refinementDepthCap` controls how deep `applyEditWithDiff(...)` continues nested path-aware refinement.
- Higher values preserve more fine-grained nested `ops` on deep trees, but cost more on pathological depth.
- Lower values switch earlier to coarse splice ops, usually improving worst-case latency.
- Invalid values are normalized to the default.
- `maxComparedNodes` / `maxAnchorCandidates` / `maxOps` / `maxSubtreeNodes` / `maxMilliseconds`
  together define the default hard diff budget: the goal is “be fine-grained in normal cases, degrade immediately once cost escapes”, not “force a minimal patch for every input”.
- Internally these budgets are accumulated and propagated through an explicit `DiffBudgetState`; budget exhaustion is treated as an expected degradation condition, not as a throw/catch exception path, and the diff directly falls back to coarse splice / conservative output.
- When the edit actually stays on the incremental update path, `applyEditWithDiff(...)` first reuses the incremental dirty-zone source window and only refines diff inside that root window; outside the dirty window it treats the root ranges as stable instead of refining the whole root tree.

| Diff Option | Default | Effect |
|-------------|---------|--------|
| `refinementDepthCap` | `64` | Maximum nested structural-diff refinement depth before degrading to coarse splice ops |
| `maxComparedNodes` | `20000` | Total node-comparison budget for one diff refinement pass; once exceeded the diff degrades immediately |
| `maxAnchorCandidates` | `128` | Maximum unique-anchor candidates considered during one diff refinement pass; once exceeded anchor refinement is skipped |
| `maxOps` | `512` | Maximum emitted structural diff ops for one refinement pass; once exceeded the diff falls back to root-level splice output |
| `maxSubtreeNodes` | `256` | Largest subtree still eligible for nested fine-grained refinement; larger subtrees degrade directly to coarse splices |
| `maxMilliseconds` | `8` | Soft wall-clock budget for one refinement pass; once exceeded the diff degrades to a coarser shape |

### Fallback reason reference

Validation and consistency failures:

- `INVALID_EDIT_RANGE`: offsets are invalid against old `doc.source` (negative, inverted, or out of bounds).
- `NEW_SOURCE_LENGTH_MISMATCH`: `newSource.length` doesn't match applying the edit delta.
- `EDIT_TEXT_MISMATCH`: `edit.newText` doesn't match `newSource` at `startOffset`.
- `UNKNOWN`: unexpected error (bugs or external exceptions).

Strategy-driven fallbacks:

- `AUTO_LARGE_EDIT`: the auto strategy detected a too-large edit ratio.
- `AUTO_COOLDOWN`: the auto strategy is temporarily in full-preferred mode.
- `FULL_ONLY_STRATEGY`: you asked for `strategy: "full-only"`.
- `INTERNAL_FULL_REBUILD`: the guarded incremental path escalated to a full rebuild internally.

### `applyEdit` decision flow

The top half is the session-layer strategy gate; the bottom half is what happens inside the internal incremental
updater.

```mermaid
flowchart TD
    A["applyEdit(edit, newSource)"] --> B{strategy?}
    B -->|full - only| C["full rebuild"]
    C --> C1["✗ full-fallback · FULL_ONLY_STRATEGY"]
    B -->|auto / incremental - only| D{"auto &&<br/>editRatio > threshold?"}
    D -->|yes| E["full rebuild"]
    E --> E1["✗ full-fallback · AUTO_LARGE_EDIT"]
    D -->|no| F{"auto &&<br/>in cooldown window?"}
    F -->|yes| G["full rebuild"]
    G --> G1["✗ full-fallback · AUTO_COOLDOWN"]
    F -->|no| H["enter internal incremental path ↓"]
    H --> V{"edit range<br/>valid?"}
    V -->|no| V1["✗ full-fallback · validation error code"]
    V -->|yes| FP{"options fingerprint<br/>compatible?"}
    FP -->|no| FP1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    FP -->|yes| ZE{"zone list<br/>non-empty?"}
    ZE -->|no| ZE1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    ZE -->|yes| ZL{"zone count<br/>> 1?"}
    ZL -->|no| ZL1["✗ full-fallback · INTERNAL_FULL_REBUILD<br/>(low-zone guard)"]
    ZL -->|yes| TG{"tail coverage<br/>safe?"}
    TG -->|no| TG1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    TG -->|yes| DZ["locate dirty zone range"]
    DZ --> RP["continuous reparse from clean left anchor<br/>+ signature-driven right re-convergence<br/>(doubling window / stray-open guard)"]
    RP --> BG{"expansion bytes<br/>over budget?"}
    BG -->|yes| BG1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    BG -->|no| LG{"left overhang<br/>or skeleton change?"}
    LG -->|yes| LG1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    LG -->|no| AS["assemble: left as-is +<br/>reparsed result +<br/>right lazy delta shift"]
    AS --> OK["✓ incremental"]
```

---

## Result Handling

`session.applyEdit(...)` returns a safe result object — no try/catch needed.

```ts
const result = session.applyEdit(edit, newSource);
if (result.mode === "full-fallback") {
    console.log(result.fallbackReason);
}
```

## Batched Edits (IME / Formatting / Collaboration)

The API processes one edit per call. If you have a batch of edits:

1. Apply them sequentially via `session.applyEdit(...)`, in the same order you used to build the final `newSource`. (Recommended — easier to debug.)
2. Merge the patches into a single large edit in the editor layer, then make one call.

If your UI stores diff payloads for inspection, avoid frame-level overwrite coalescing. In a single frame with multiple
edits, a later `isNoop: true` can overwrite a meaningful earlier diff.

## Pairing With `parseSlice` (Token Walker)

A common editor pipeline — "structural cache picks the region, token-walker tokenizes it locally":

1. Keep `doc.tree` / `doc.zones` updated with `session.applyEdit(...)`.
2. Use a structural query (e.g. `nodeAtOffset` / `enclosingNode`) to select a region.
3. Call `parseSlice(fullText, node.position, dsl, tracker)` to re-parse only that region into `TextToken[]`.

This works because `doc.tree` positions always point into the full `newSource` (trackPositions is forced on internally).

---

## Performance

### Lazy delta shifting (1.2.4+)

Since 1.2.4, right-side zone reuse uses lazy delta shifting: each zone stores only an O(1) offset delta, and node
positions are materialized on first consumer access to `doc.tree` or `doc.zones[i].nodes`. Consecutive head-of-file
edits automatically stack deltas without intermediate materialization.

- **Head-of-file edits are no longer expensive.** Previously every edit deep-copied the entire right-side subtree; now
  it just records a number.
- **Middle/tail edits are as fast as before** (the dirty range is small by definition).
- The only "payment" happens when you actually traverse `doc.tree` for rendering/export.

### Zone Splitting and Measured Performance

Incremental performance depends on zone count — more zones mean a smaller dirty window per edit.

**Problem:** Before 1.2.4, `buildZones(...)` only split at `raw` / `block` nodes. Pure-inline documents produced just 1 zone, equivalent to a full rebuild.

**Solution:** 1.2.4 introduced `softZoneNodeCap` (default 64) in the internal incremental zone builder — consecutive non-breaker nodes exceeding this count are automatically split. Split points always land on node boundaries, so they remain valid re-convergence boundaries for the reuse logic. The public `buildZones(...)` API is unaffected.

```ts
const session = createIncrementalSession(source, {handlers}, {
    softZoneNodeCap: 128,  // larger zones → less signature overhead, but wider dirty windows
});
```

#### Low-zone guard

When the previous snapshot has ≤ 1 zone, the incremental path skips directly to a full rebuild — with only 1 zone there's nothing to reuse, and all incremental overhead is wasted. Returns `INTERNAL_FULL_REBUILD`.

#### Measured data (1 MB document, Kunpeng 920 aarch64, Node v24.14.0)

| Scenario | Zones | Incremental median | Full | Speedup | GC stability |
|----------|-------|--------------------|------|---------|-------------|
| Pure inline (softCap=64) | 264 | ~12 ms | ~127 ms | **~10×** | 50 consecutive edits stable, median ~9 ms |
| Sparse raw (1 breaker / 50 lines) | 1571 | ~12 ms | ~130 ms | **~10×** | — |
| Medium raw (1 breaker / 20 lines) | 3757 | ~15 ms | ~130 ms | **~9×** | — |
| Dense raw (1 breaker / 10 lines) | 7015 | ~19 ms | ~130 ms | **~7×** | — |
| Very dense raw (1 breaker / 3 lines) | 17871 | ~38 ms | ~136 ms | **~3.5×** | — |

> Same machine and methodology as the [Performance](en-Performance) page. Edit position fixed at head of file (worst case), single character replacement.

Zones are not "more is always better" — each zone carries constant overhead for signature computation, assembly stitching, and delta shifting. The sweet spot is a few hundred to a few thousand; above ~10K the per-zone overhead starts to dominate.

Rule of thumb: **once full rebuild latency becomes noticeable (say > 10 ms), zone splitting brings incremental into usable range.**

#### Mermaid: zone splitting decision

```mermaid
flowchart TD
    N["top-level node sequence"] --> IS{"node is<br/>raw / block?"}
    IS -->|yes| FH["flush accumulated soft zone"]
    FH --> HB["hard boundary: own zone"]
    HB --> IS
    IS -->|no| ACC["accumulate into current soft zone"]
    ACC --> CAP{"accumulated count<br/>≥ softZoneNodeCap?"}
    CAP -->|yes| FS["flush current soft zone"]
    FS --> IS
    CAP -->|no| IS
```

### Practical advice

- Large document + high edit frequency: use a session, let lazy shifting accumulate, and only read `doc.tree` on render frames.
- Large document + only need local tokens: pair with `parseSlice(...)` for the best ROI.
- Treat options as immutable. `parseIncremental(...)` snapshots `options` into `doc.parseOptions` (handlers' plain object/array fields are cloned recursively).
- Keep your `handlers` reference stable across edits — same function references mean the same fingerprint, which means no unnecessary full rebuilds.

---

## Pitfalls

- `oldEndOffset` is exclusive. Off-by-one errors here silently trigger a fallback.
- Offsets are JavaScript string offsets (UTF-16 code units). If you're bridging from a native editor that uses byte offsets or Unicode scalar values, you'll need to convert.
- `edit.newText` must match `newSource` at `startOffset`, otherwise you get `EDIT_TEXT_MISMATCH`. This is the most common mistake — usually it means `newSource` was built with a stale version of the document.
- Raw/block forms depend on real newlines. `"\\n"` is not the same as `"\n"` — this trips people up when constructing edits programmatically.

---

## `parseIncremental(...)` Contract (low-level)

For normal editor integration, prefer `createIncrementalSession(...)` directly.

```ts
const doc = parseIncremental(source, options);
```

`doc` guarantees:

- `doc.source` is exactly the input `source`.
- `doc.tree` is structural parse output with `trackPositions` forced on.
- `doc.zones` is built from `doc.tree` via `buildZones(...)`.
- Every node used by zones carries source positions (offset/line/column) relative to `doc.source`.

How `options` behaves:

- `trackPositions` is ignored/overridden to `true` on this path.
- `options` are captured into an internal snapshot (`handlers` plain object/array fields are cloned recursively).
- Reuse compatibility is checked by internal option fingerprinting on effective parser behavior (syntax/forms/handler function identities).
- Re-passing a new `options` object with behavior-equivalent values won't force a full rebuild.

---

## Boundary Rules (internal updater)

The update is zone-bounded, not an arbitrary window reparse. Understanding these rules helps explain why certain cases fall back to full rebuild.

**Correctness invariant.** Since 1.5.1 the low-level updater is held to a single contract: `updateIncremental(doc, edit, newSource).tree` deep-equals `parseStructural(newSource, options).tree` (node structure **and** positions), for *every* input — including malformed, deeply-nested, and CRLF documents. Whenever that cannot be cheaply guaranteed, the updater falls back to a full rebuild rather than reusing. Incremental reuse is best-effort *for performance*; it never trades away correctness.

1. **Initial dirty range (zone-level):**
    - `findDirtyRange` locates the dirty window in a single linear pass that simultaneously detects overlap and records the insertion index (fused into one traversal since 1.2.5).
    - If the edit overlaps existing zones: start with "overlap range + one zone left + one zone right". If the edit is a pure insertion with no overlap: start from the insertion neighbors with a one-zone left lookbehind. The left anchor `from` is strictly left of the edit.
2. **Right-side signature-driven re-convergence (1.5.1):**
    - The dirty window is re-parsed **continuously** from the (provably clean) left anchor — not as an isolated slice — so a construct bleeding rightward out of the dirty region is reflected.
    - The window is grown by doubling until a freshly parsed zone re-converges with a cached old zone on **same new-coordinate offset boundary + same structural signature + non-truncated + cross-window stability**, and only from that point are old right zones reused. A committed prefix containing a *stray open* (a degraded `$$tag(` left in text, scanned recursively) is rejected — the parser's degradation is non-prefix-monotonic, so such a window is not trustworthy and the window is extended (to EOF if needed, i.e. reuse nothing = correct full re-parse of the tail).
    - Zone signatures use a bounded sampling hash (first/last 32 chars), making per-node comparison O(1).
3. **Left-side reuse guards (1.5.1):**
    - *Args-overhang guard:* if any reused-left zone's subtree reads past the edit offset (a degenerate `findTagArgClose` failure can leave an arg text node spanning past its construct), fall back to a full rebuild.
    - *Structural-token skeleton:* the dirty region's structural-token skeleton (`tagPrefix` / `tagOpen` / `tagClose` / `tagDivider` / `endTag` / `rawOpen` / `blockOpen` / whole-line `rawClose` / `blockClose` / escape, scanned overlapping-prefix-correctly) is compared old-vs-new. A change is exactly what lets a left construct's forward scan reach into the dirty region (or a degraded dirty construct merge leftward), so on any skeleton change the updater falls back to a full rebuild. An unchanged skeleton on a plain-text edit reuses the left zones safely.
4. **Expansion budget guard:**
    - Re-convergence tracks cumulative reparsed bytes (`2 × newSource.length` budget). Once exceeded, bail out to full rebuild — guaranteeing the worst case never degrades into repeated window growth.
5. **Lazy delta shifting (1.2.4+, position fix in 1.5.1):**
    - Reused right-side zones store a `pendingDelta` instead of deep-copying; node positions are materialized on first consumer access, and are always re-resolved against the new position tracker — even when the net offset delta is `0`, since a same-length edit can still change line/column by adding or removing a newline.
6. **Malformed-snapshot fallback:**
    - If the input snapshot looks unsafe (empty zones, ≤1 zone, broken tail coverage), fall back to full rebuild immediately.
7. **Stack safety:** every tree traversal in the updater uses an explicit heap stack — no recursion — so deeply nested documents cannot overflow the call stack.
8. **Full-rebuild path constant optimization (1.2.5+):**
    - `cloneParseOptions` deferred until incremental path is confirmed; the already-built `positionTracker` is reused during fallback rebuild.

---

## Version semantics notes

Incremental API version differences, upgrade impact, and recovery-shape changes such as the `1.4.1` EOF unclosed-inline behavior now live on:

- [Version Semantics Notes](en-Version-Semantics)

---

## Type Reference

### `IncrementalEdit`

```ts
export interface IncrementalEdit {
    startOffset: number;
    oldEndOffset: number; // exclusive, in old source offsets
    newText: string;
}
```

`startOffset` / `oldEndOffset` are offsets into the old text (`session.getDocument().source`). `newText` must match `newSource.slice(startOffset, startOffset + newText.length)`.

### `IncrementalDocument`

```ts
export interface IncrementalDocument {
    source: string;
    zones: readonly Zone[];
    tree: readonly StructuralNode[];
    parseOptions?: IncrementalParseOptions;
}
```

### `IncrementalParseOptions`

```ts
export type IncrementalParseOptions = Omit<
    StructuralParseOptions,
    "trackPositions" | "baseOffset" | "tracker"
>;
```

It is nearly identical to `StructuralParseOptions`, minus three fields managed internally by the incremental engine. Available fields:

| Field | Inherited from | Purpose |
|-------|---------------|---------|
| `handlers` | `ParserBaseOptions` | Tag handler map (keep references stable for better incremental reuse) |
| `allowForms` | `ParserBaseOptions` | Allowed tag forms (`inline` / `raw` / `block`) |
| `implicitInlineShorthand` | `ParserBaseOptions` | Implicit inline shorthand toggle |
| `depthLimit` | `ParserBaseOptions` | Maximum nesting depth (default 50) |
| `syntax` | `ParserBaseOptions` | Custom DSL syntax tokens |
| `tagName` | `ParserBaseOptions` | Custom tag-name character rules |
| ~~`trackPositions`~~ | Omitted | Forced on internally, cannot be overridden |
| ~~`baseOffset`~~ | Omitted | Internal to incremental slice updates |
| ~~`tracker`~~ | Omitted | Internal to incremental slice updates |

In practice, if you already have an options object for `parseStructural`, you can pass the same object to `createIncrementalSession` — the omitted fields are ignored internally (TypeScript will flag them at the type level, but semantically they have no effect).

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
    softZoneNodeCap?: number;
    diff?: IncrementalDiffRefinementOptions;
}

export interface IncrementalDiffRefinementOptions {
    refinementDepthCap?: number;
    maxComparedNodes?: number;
    maxAnchorCandidates?: number;
    maxOps?: number;
    maxSubtreeNodes?: number;
    maxMilliseconds?: number;
}
```

`softZoneNodeCap` controls the internal zone builder's soft splitting threshold. Default is `64`. Minimum effective value is 2 (clamped internally).

### Type derivation

The public export surface for incremental types is intentionally small. Diff fragment types are not exported as standalone root-level names — the stable contract is `TokenDiffResult`. Derive finer types from fields:

```ts
type DiffPatch = TokenDiffResult["patches"][number];
type DiffRange = TokenDiffResult["unchangedRanges"][number];
type DiffOp = TokenDiffResult["ops"][number];
```

### Exports

```ts
import {
    createIncrementalDirtyRange,
    createIncrementalSession,
    parseIncremental,
} from "yume-dsl-rich-text";

import type {
    DirtyRangeGetter,
    DirtyRangeTester,
    IncrementalDiffRefinementOptions,
    IncrementalDocument,
    IncrementalEdit,
    IncrementalParseOptions,
    IncrementalSessionApplyResult,
    IncrementalSessionApplyWithDiffResult,
    IncrementalSessionOptions,
    SourceOffsetRange,
    TokenDiffResult,
} from "yume-dsl-rich-text";
```
