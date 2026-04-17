# Incremental Parsing

[Performance](en-Performance) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

`parseStructural(...)` is already fast, but if you're building an editor, you really don't want to re-scan the entire
document on every keystroke. This page covers the incremental structural cache API in `yume-dsl-rich-text` — it lets you
reparse only the part that changed and reuse everything else.

> `createIncrementalSession(...)` and `parseIncremental(...)` are now documented as supported public APIs.
> Incremental heuristics and performance strategies will continue to evolve, but the session-first contract, result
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

## Quick Start (Editor Integration)

The recommended approach: create a session with `createIncrementalSession(...)` and call `session.applyEdit(...)` for
each edit. The session guarantees correctness — it'll take the incremental fast path when it can, and silently fall back
to a full rebuild when it can't.

Plain-English version:

- `createIncrementalSession(...)` = default daily API (recommended).
- `parseIncremental(...)` = optional low-level bootstrap API (only when you intentionally manage the first snapshot yourself).

```ts
import {createParser} from "yume-dsl-rich-text";
import {createIncrementalSession} from "yume-dsl-rich-text";

const handlers = {/* ... */};
const dsl = createParser({handlers});

// 1) Recommended default: start directly from session
const session = createIncrementalSession(
    initialText,
    {handlers},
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
    const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
    const doc = result.doc;
    // result.mode: "incremental" | "full-fallback"
    // result.fallbackReason: present only for full-fallback
}
```

## Plain-English mental model: what `parseIncremental` and the session actually are

If you're seeing this API for the first time, the signature can look heavier than it really is. Step back and think
about the actual editor problem you're solving:

1. you have a full document
2. the user changed a small part of it
3. you do not want to re-parse the entire thing every time
4. but you also cannot afford to be wrong

This API exists to solve exactly that, and it really only splits the job into two roles.

### Role 1 (optional low-level): `parseIncremental(...)` = “take an initial structural snapshot”

It does three simple things:

1. takes the full `source`
2. runs one structural parse
3. packages the result into a snapshot object `doc`

That snapshot mainly contains:

- `doc.source`: the full current text
- `doc.tree`: the current structural tree
- `doc.zones`: the partitioning data used for incremental reuse

In plain English:

> “Take the current document and capture one structural snapshot with positions and zone boundaries.”

It does **not** manage future edits. It only builds the starting state.

Another way to say it:

- call it when you intentionally want to own the initial snapshot as data
- it turns the current full source into a structural cache
- it does not keep watching future edits for you

So do not think of `parseIncremental(...)` as “the incremental updater”.  
It is much closer to:

> “boot the incremental system and create the first snapshot”

### Role 2: `createIncrementalSession(...)` = “hold that snapshot and keep applying edits”

This API does not return a class. It is basically a **stateful function bundle**.

If the phrase “closure-backed” feels too abstract, ignore the jargon and think of it this way:

> “Inside, there is a variable like `currentDoc`. The returned methods just read it, advance it, diff it, or replace
> it.”

So the session is quietly remembering:

- the latest `source`
- the latest `tree`
- the latest `zones`

Every edit you send to it is really saying:

> “Please move your internal `currentDoc` forward to the next version.”

The easiest mental model is:

> “It keeps the current `doc` inside, then gives you four methods to read it, advance it, diff it, or rebuild it.”

So the session is always holding “the latest structural snapshot”, and every new edit asks it to decide:

- can this stay incremental?
- should this rebuild from scratch instead?
- do you also want a structural diff back?

### A very practical mental model: the session is a document steward

- `parseIncremental(...)`: optional low-level bootstrap (when you want to own the first snapshot yourself)
- `getDocument()`: show me the current record
- `applyEdit(...)`: advance the record by one edit
- `applyEditWithDiff(...)`: advance the record and attach a change report
- `rebuild(...)`: throw away the guesswork and rebuild the record from scratch

It sounds a bit low-tech, but it matches how you actually integrate it.

### What the 4 methods actually do

#### `getDocument()`

The simplest one: **return the snapshot the session is currently holding**.

Use it when you need to:

- read the latest `doc.source`
- render / lint / inspect from the latest `doc.tree`
- build `newSource` yourself if your editor only gave you the edit tuple

It does **not** advance state. It only reads.

Think:

> “show me the current cache”

#### `applyEdit(edit, newSource, options?)`

This is the main entry point: **advance the snapshot, without asking for an explicit diff**.

Plain-English version:

> “Here is the old-text edit tuple, and here is the full updated text. Please move your internal snapshot forward to the
> new version.”

Its return value gives you:

- `doc`: the updated snapshot
- `mode`: whether it stayed incremental or fell back to full rebuild
- `fallbackReason`: why it fell back, if it did

For most editor integrations, this is all you need.

One common question here is:

> “If I already pass `newSource`, why do I also need `edit`?”

Because those two pieces of information solve different problems:

- `edit` tells the session **which region of the old document changed**
- `newSource` tells the session **what the full new document now looks like**

Together, they let the session:

1. validate that the edit description is self-consistent
2. reparse only the affected area when possible
3. safely fall back to full rebuild when needed

If you only gave `newSource`, it would be much harder to know where to focus the incremental work.  
If you only gave `edit`, it would be much harder to verify that the final full document is actually the one you
intended.

#### `applyEditWithDiff(edit, newSource, options?)`

This is the “same update, but also give me the structural diff” version of `applyEdit(...)`:

- it still advances the session snapshot
- it also returns `diff`

Use it when you want to:

- do partial UI refresh
- sync structural changes into another cache
- know exactly which structural regions changed on this edit

If you do not need the diff, prefer `applyEdit(...)` and keep things simpler.

Also note one very important semantic point:

- `applyEdit(...)` advances the session
- `applyEditWithDiff(...)` also advances the session

The second one is **not** a “peek without committing” API.  
It is still a real edit application — it just also gives you the structural diff.

So if you want to inspect a diff without mutating your real session, do it on a separate temporary session.

#### `rebuild(newSource, options?)`

This one is exactly what it sounds like: **skip the incremental guesswork and rebuild a fresh snapshot from scratch**.

Use it when:

- you intentionally want a full rebuild
- the external state changed so much that incremental reuse is not worth it
- you want a manual reset / debugging / explicit fallback path

In real integrations, keeping this explicit escape hatch is healthy engineering, not a failure.

### The most practical integration advice

If your only goal is to wire this into an editor:

1. first load: create a `session` directly with `createIncrementalSession(...)`
2. keep `parseIncremental(...)` for low-level/bootstrap-only cases
3. call `session.applyEdit(...)` for normal edits
4. switch to `session.applyEditWithDiff(...)` only when you truly need the structural diff

Start with that mental model. Then come back to the exact signatures, result fields, fallback reasons, and internal
heuristics later.

### Even more bluntly: which API should you reach for?

#### You just want the structural cache to stay current

Use:

```ts
session.applyEdit(...)
```

#### You want the cache to stay current and you also need “what changed?”

Use:

```ts
session.applyEditWithDiff(...)
```

#### You do not trust the current cache anymore, or the config changed a lot

Use:

```ts
session.rebuild(...)
```

#### You are just opening the document and need the very first cache

Use:

```ts
parseIncremental(...)
```

### The 3 most common misunderstandings

#### Misunderstanding 1: `parseIncremental(...)` will keep tracking future edits for me

It will not. It only creates the first snapshot.

#### Misunderstanding 2: `getDocument()` gives me some historical immutable archive

Not really. It gives you **the current snapshot held by the session right now**.

#### Misunderstanding 3: `applyEditWithDiff(...)` is the more “official” version of `applyEdit(...)`

It is not. It is simply the same state advancement plus an extra diff payload.  
If you do not consume the diff, `applyEdit(...)` is still the simpler default.

### Easy start: first explain `createIncrementalSession(...)` itself

Before talking about the four returned methods, explain the factory itself:

```ts
const session = createIncrementalSession(
    source,
    options,
    sessionOptions,
);
```

#### When you use it

- you are not parsing once; you want to keep accepting later edits
- you are building an editor, live preview, IDE integration, or any long-lived document workflow
- you do not want to manually carry the previous document snapshot around yourself

#### What it does

It does not give you “more parse data right away”. Its real job is:

> **create a long-lived incremental session**

That session keeps remembering the latest state of the document, and every later edit moves that state forward.

#### Why it needs these parameters

##### `source`

Because the session must know what the current full document is before it can track later edits.

##### `options?`

Because the initial parse still needs parse configuration such as handlers or limits.

##### `sessionOptions?`

Because some controls are about session runtime behavior rather than parse tree meaning.

#### What it returns

It returns a session object with four methods:

- `getDocument`
- `applyEdit`
- `applyEditWithDiff`
- `rebuild`

Now explain them one by one, separately.

### `getDocument()`: when to use it, what it does, why it takes nothing, what it returns

```ts
const doc = session.getDocument();
```

#### When you use it

- you want the latest `tree`
- you want the latest `source`
- you need the old source in order to build `newSource` yourself
- you want to see which snapshot the session is currently holding

#### What it does

Its job is very simple:

> **return the latest snapshot currently stored in the session**

It does not parse, advance, or diff. It only reads current state.

#### Why it takes no parameters

Because you are not submitting a new edit here. You are only reading the snapshot the session already has.

#### What it returns

The current `IncrementalDocument`.

#### Typical example

```ts
const previous = session.getDocument();
const newSource =
    previous.source.slice(0, startOffset) +
    newText +
    previous.source.slice(oldEndOffset);
```

### `applyEdit(...)`: when to use it, what it does, why it needs those inputs, what it returns

```ts
const result = session.applyEdit(
    {startOffset, oldEndOffset, newText},
    newSource,
    options,
);
```

#### When you use it

- normal editing flow
- after the user typed, deleted, pasted, or replaced text
- you want to move the session to the next version
- you do not need a separate structural diff payload

#### What it does

Its job is:

> **move the session from the old version to the new version described by this edit**

If incremental reuse is safe, it stays incremental.  
If not, it falls back to a full rebuild — but still updates the session to the latest version.

#### Why it needs `edit`

Because the session needs to know which part of the old text changed, so it can focus incremental work on the affected
area.

#### Why it needs `newSource`

Because the session also needs the final truth: what the full document looks like after the edit.

#### Why it optionally needs `options?`

Because sometimes you want this call to use slightly different parse settings without recreating the whole session.

#### What it returns

`IncrementalSessionApplyResult`, usually consumed through:

- `doc`
- `mode`
- `fallbackReason`

#### Typical example

```ts
const result = session.applyEdit(edit, newSource);

render(result.doc.tree);
updateOutline(result.doc.tree);
```

### `applyEditWithDiff(...)`: when to use it, what it does, why it needs those inputs, what it returns

```ts
const result = session.applyEditWithDiff(
    {startOffset, oldEndOffset, newText},
    newSource,
    options,
);
```

#### When you use it

- you want the latest `doc`
- and you also want to know which structures changed
- for partial refresh, targeted invalidation, patching, or selective downstream updates

#### What it does

Its job is:

> **advance the session to the next version and also return a structural diff**

It is not just an inspection helper. It is still a real edit application.

#### Why the inputs are the same as `applyEdit(...)`

Because it is doing the same base job: turning the old version into the new version.  
The extra diff is an additional output, not a different kind of edit submission.

#### What it returns

`IncrementalSessionApplyWithDiffResult`.

In practical terms, that means:

- everything you already get from `applyEdit(...)`
- plus `diff`

#### Typical example

```ts
const result = session.applyEditWithDiff(edit, newSource);

refreshChangedPanels(result.diff);
render(result.doc.tree);
```

#### Most important warning

This is not “preview the diff without committing”.  
Like `applyEdit(...)`, it really does advance the internal session state.

### `rebuild(...)`: when to use it, what it does, why it needs those inputs, what it returns

```ts
const doc = session.rebuild(newSource, options);
```

#### When you use it

- you explicitly want a full rebuild
- the edit is so large that incremental reuse is not worth trusting
- external config changed a lot
- you want a manual reset path

#### What it does

Its job is:

> **stop trying to reuse the old structure and rebuild a fresh snapshot from the new full source**

#### Why it needs `newSource`

Because it is rebuilding the new document, not the old one.

#### Why it optionally needs `options?`

Because rebuild still needs parse configuration, and this is a natural place to change it.

#### What it returns

A rebuilt `IncrementalDocument`.

Unlike `applyEdit(...)`, it returns the snapshot directly rather than an apply-result wrapper.

#### Typical example

```ts
const doc = session.rebuild(nextSource, {handlers});

render(doc.tree);
```

### If you only remember one practical call order, remember this

1. `createIncrementalSession(...)` — create the long-lived session (default)
2. use `applyEdit(...)` for normal edits
3. use `applyEditWithDiff(...)` when you need structural diff
4. use `rebuild(...)` when you do not want incremental reuse
5. use `parseIncremental(...)` only for low-level/manual snapshot workflows

## Latest Version (1.3.8) — Copy/Paste Usage

Here's the pattern you'll want to copy:

1) **Recommended (session-first)**

```ts
const session = createIncrementalSession(initialSource, {handlers});
const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
const doc = result.doc;
```

As of `1.2.3`, the low-level updater exports have been removed from the public surface — use the session API instead.

### If `newSource` Is Not Available

The incremental API requires `newSource` (the full updated text). If all you have is
`(startOffset, oldEndOffset, newText)`, you'll need to build `newSource` yourself on the caller side:

```ts
function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
    return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

const previous = session.getDocument();
const newSource = applyEdit(previous.source, startOffset, oldEndOffset, newText);
const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
```

### Smallest usable version (copy this first)

```ts
const session = createIncrementalSession(source, {handlers});

const result = session.applyEdit(
    {startOffset, oldEndOffset, newText},
    nextSource,
);

render(result.doc.tree);
```

If you need partial refresh info, switch to:

```ts
const result = session.applyEditWithDiff(
    {startOffset, oldEndOffset, newText},
    nextSource,
);

renderIncrementally(result.diff, result.doc.tree);
```

## API Overview

```ts
import {
    createIncrementalSession,
} from "yume-dsl-rich-text";
```

### Exact signatures in current release (1.3.8)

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
    ) => IncrementalSessionApplyResult; // expanded below
    applyEditWithDiff: (
        edit: IncrementalEdit,
        newSource: string,
        options?: IncrementalParseOptions,
    ) => IncrementalSessionApplyWithDiffResult; // expanded below
    rebuild: (newSource: string, options?: IncrementalParseOptions) => IncrementalDocument;
}
```

| API                                                           | Recommended             | Purpose                                                          |
|---------------------------------------------------------------|-------------------------|------------------------------------------------------------------|
| `createIncrementalSession(source, options?, sessionOptions?)` | **recommended default** | Safe session API (`applyEdit` auto-fallback + adaptive strategy) |
| `parseIncremental(source, options?)`                          | optional (low-level)    | Build an initial snapshot manually (`source`/`tree`/`zones`/`parseOptions`) |

If you also need the structural diff for each edit, call:

```ts
const result = session.applyEditWithDiff({startOffset, oldEndOffset, newText}, newSource);
```

`result.diff` contains:

- `isNoop`: `true` when this edit produced no structural token changes (`patches` and `ops` are both empty)
- `patches`: top-level token-index patches (possibly multiple segments)
- `unchangedRanges`: top-level unchanged islands
- `ops`: path-aware structural operations for nested `children` / `args` edits and scalar updates
- `dirtySpanOld` / `dirtySpanNew`: source-coordinate dirty spans in old/new documents

If precise diff refinement cannot be completed internally, `applyEditWithDiff(...)` conservatively falls back to a
whole-tree replacement diff instead of leaving the session in a partially updated state.

To keep the important details visible, here is the field-level expansion of those result types:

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
```

A few things to keep in mind here:

- `trackPositions` is forced on internally — incremental updates depend on it.
- `edit.startOffset` / `edit.oldEndOffset` are offsets into the old text (`doc.source`), and `oldEndOffset` is
  exclusive.
- `newSource` must be the full updated text — the API doesn't apply edits for you.
- `sessionOptions.strategy` supports `"auto"` (default), `"incremental-only"`, and `"full-only"`.

## `parseIncremental(...)` Contract (low-level manual bootstrap)

`parseIncremental(source, options?)` is the low-level entry point for manually building an initial snapshot.
For normal editor integration, prefer `createIncrementalSession(...)` directly.

```ts
const doc = parseIncremental(source, options);
```

Here's what `doc` guarantees:

- `doc.source` is exactly the input `source`.
- `doc.tree` is structural parse output with `trackPositions` forced on.
- `doc.zones` is built from `doc.tree` via `buildZones(...)`.
- Every node used by zones carries source positions (offset/line/column) relative to `doc.source`.

How `options` behaves:

- `trackPositions` is ignored/overridden to `true` on this path.
- `options` are captured into an internal snapshot (`handlers` plain object/array fields are cloned recursively).
- Reuse compatibility is checked by internal option fingerprinting on effective parser behavior (syntax/forms/handler
  function identities).
- Re-passing a new `options` object with behavior-equivalent values won't force a full rebuild.
- When `options` are provided to `applyEdit(...)`, the session still captures and carries that snapshot forward.

Typical usage split:

1. Recommended default: start with `createIncrementalSession(...)` and let the session own the snapshot lifecycle.
2. Low-level/manual path: call `parseIncremental(...)` when you explicitly want the initial snapshot object as standalone data.

## Version Differences (incremental API)

| Version | What changed                                                                                                                                                                                                                                                                          | Integration impact                                                                                                                                       |
|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `1.2.0` | Introduced `parseIncremental` plus low-level update helpers                                                                                                                                                                                                                           | Incremental structural cache API first appeared                                                                                                          |
| `1.2.1` | Added `createIncrementalSession(...)` + adaptive auto strategy (`mode`/`fallbackReason`)                                                                                                                                                                                              | Session-first integration became recommended                                                                                                             |
| `1.2.2` | Added right-reuse seam probe, option fingerprint checks, and internal rebuild accounting path                                                                                                                                                                                         | Behavior became safer but more conservative internally                                                                                                   |
| `1.2.3` | Removed low-level updater exports, trimmed session-only types, moved options fingerprint to internal state                                                                                                                                                                            | Public integration is session-first; rely on return-value inference                                                                                      |
| `1.2.4` | Right-side zone reuse switched to lazy delta shifting (O(1) per zone); snapshot clone uses frozen fast-path; signature hashing switched to bounded sampling (first/last 32 chars); zone splitting for pure-inline documents (`softZoneNodeCap`); low-zone guard; internal refactoring | Head-of-file edit performance greatly improved; pure-inline documents now benefit from incremental; new optional session option `softZoneNodeCap`        |
| `1.2.5` | `cloneParseOptions` deferred until incremental path is confirmed; full-rebuild fallback reuses the already-built position tracker; `findDirtyRange` fused into a single pass (overlap detection and insertion-index search combined)                                                  | Reduced constant overhead on full-rebuild paths (saves one clone + one tracker build)                                                                    |
| `1.3.8` | Added `applyEditWithDiff(...)`; top-level diff now supports multiple unchanged islands; path-aware `ops` added internally; public exports trimmed to result-facing types                                                                                                              | Callers can consume structural diffs directly without implementing their own tree diff; fine-grained diff fragment types are inferred from result fields |

If you're on older docs or examples, always match your usage to the version you actually have installed.

## `createIncrementalSession` Semantics

`createIncrementalSession(...)` returns a closure-based state container. It keeps one mutable `currentDoc` internally
and exposes four methods:

- `getDocument()`: read the current snapshot
- `applyEdit(edit, newSource, options?)`: apply one edit and advance the internal snapshot
- `applyEditWithDiff(edit, newSource, options?)`: apply one edit, advance, and return structural diff payload
- `rebuild(newSource, options?)`: force a full rebuild and replace the internal snapshot

This means you don't need to manually thread `doc` through each edit — the session handles that for you.

### Strategy behavior

- `strategy: "incremental-only"`:
    - always attempts the low-level incremental update first
    - falls back to full rebuild only when the low-level update fails
- `strategy: "full-only"`:
    - always does a full rebuild
    - `fallbackReason` is `FULL_ONLY_STRATEGY`
- `strategy: "auto"` (default):
    - may force a full rebuild for large edits
    - may enter a temporary full-preferred cooldown window
    - otherwise attempts incremental update first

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
    DZ --> RP["reparse dirty window<br/>+ right-boundary stabilization"]
    RP --> BG{"expansion bytes<br/>over budget?"}
    BG -->|yes| BG1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    BG -->|no| RZ{"right-side zones<br/>to reuse?"}
    RZ -->|no| AS
    RZ -->|yes| SP{"right-seam<br/>probe passes?"}
    SP -->|no| SP1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    SP -->|yes| AS["assemble: left as-is +<br/>reparsed result +<br/>right lazy delta shift"]
    AS --> OK["✓ incremental"]
```

### Auto-policy defaults

| Option                        | Default | Effect                                                                                                   |
|-------------------------------|---------|----------------------------------------------------------------------------------------------------------|
| `maxEditRatioForIncremental`  | `0.2`   | If `max(replacedLen, insertedLen) / previousSourceLen` is larger, force full rebuild (`AUTO_LARGE_EDIT`) |
| `sampleWindowSize`            | `24`    | Number of recent samples kept for adaptation                                                             |
| `minSamplesForAdaptation`     | `6`     | Minimum samples before adaptation is allowed                                                             |
| `maxFallbackRate`             | `0.35`  | If fallback rate in window exceeds this, switch to full-preferred cooldown                               |
| `switchToFullMultiplier`      | `1.1`   | If avg incremental time is greater than `avg full time * multiplier`, switch to full-preferred cooldown  |
| `fullPreferenceCooldownEdits` | `12`    | Number of edits to stay in full-preferred cooldown (`AUTO_COOLDOWN`)                                     |

### Fallback reason mapping

There are two categories of fallback reasons. First, validation and consistency failures from the low-level update:

- `INVALID_EDIT_RANGE`
- `NEW_SOURCE_LENGTH_MISMATCH`
- `EDIT_TEXT_MISMATCH`
- `UNKNOWN`

And then strategy-driven fallbacks, where the session deliberately chose a full rebuild:

- `AUTO_LARGE_EDIT`
- `AUTO_COOLDOWN`
- `FULL_ONLY_STRATEGY`
- `INTERNAL_FULL_REBUILD`

### Internal rebuild accounting (auto strategy)

Sometimes the internal incremental updater itself decides a full `parseIncremental(...)` rebuild is the right call — for
example when the seam probe rejects a stitch, the option fingerprint doesn't match, the snapshot looks malformed, or the
expansion budget is blown.

When that happens, `session.applyEdit(...)` returns `mode: "full-fallback"` with
`fallbackReason: "INTERNAL_FULL_REBUILD"`. This way your external telemetry and benchmarks stay aligned with the actual
work that was done.

## Result Handling (Session API)

`session.applyEdit(...)` returns a safe result object — you don't need a try/catch boundary around it.

```ts
const result = session.applyEdit(edit, newSource);
if (result.mode === "full-fallback") {
    console.log(result.fallbackReason);
}
```

Here's a quick reference for each `fallbackReason`:

- `INVALID_EDIT_RANGE`: your offsets are invalid against `doc.source` (negative, inverted, or out of bounds).
- `NEW_SOURCE_LENGTH_MISMATCH`: `newSource.length` doesn't match what you'd get by applying the edit delta to the
  previous source.
- `EDIT_TEXT_MISMATCH`: `edit.newText` doesn't match `newSource` at `edit.startOffset`.
- `UNKNOWN`: something unexpected happened (bugs or external exceptions).
- `AUTO_LARGE_EDIT`: the auto strategy detected a too-large edit ratio.
- `AUTO_COOLDOWN`: the auto strategy is temporarily in full-preferred mode.
- `FULL_ONLY_STRATEGY`: you asked for `strategy: "full-only"`, so full rebuild it is.
- `INTERNAL_FULL_REBUILD`: the guarded incremental path escalated to a full rebuild internally.

## Batched Edits (IME / Formatting / Collaboration)

The API processes one edit per call. If you have a batch of edits, there are two common approaches:

1. Apply them sequentially via `session.applyEdit(...)`, in the same order you used to build the final `newSource`.
2. Merge the patches into a single large edit in the editor layer, then make one call.

In practice, approach 1 is usually easier to debug.

If your UI stores diff payloads for inspection, avoid frame-level overwrite coalescing (for example, "keep only the last
diff in this animation frame"). In a single frame with multiple edits, that can overwrite a meaningful diff with a later
`isNoop: true` result and look like "diff randomly disappeared".

## Pairing With `parseSlice` (Token Walker)

A really common editor pipeline is "structural cache picks the region, token-walker tokenizes it locally":

1. Keep `doc.tree` / `doc.zones` updated with `session.applyEdit(...)`.
2. Use a structural query (for example `nodeAtOffset` / `enclosingNode` from `yume-dsl-token-walker`) to select a
   region.
3. Call `parseSlice(fullText, node.position, dsl, tracker)` to re-parse only that region into `TextToken[]`.

## Performance Tips

Since 1.2.4, right-side zone reuse uses **lazy delta shifting**: each zone stores only an O(1) offset delta, and node
positions are materialized on first consumer access to `doc.tree` or `doc.zones[i].nodes`. Consecutive head-of-file
edits automatically stack deltas without intermediate materialization.

Here's what that means in practice:

- **Head-of-file edits are no longer expensive.** Previously every edit deep-copied the entire right-side subtree; now
  it just records a number.
- **Middle/tail edits are as fast as before** (the dirty range is small by definition).
- The only "payment" happens when you actually traverse `doc.tree` for rendering/export — at that point accumulated
  deltas are applied in a single pass.

Some practical advice from profiling:

- Large document + high edit frequency: use a session, let lazy shifting accumulate, and only read `doc.tree` on render
  frames.
- Large document + only need local tokens: pair with `parseSlice(...)` for the best ROI — the structural cache locates
  the region, the token-walker re-parses locally.
- Treat options as immutable. `parseIncremental(...)` snapshots `options` into `doc.parseOptions` (handlers' plain
  object/array fields are cloned recursively) to prevent external mutation from causing ghost behavior.
- Keep your `handlers` reference stable across edits. Incremental reuse is gated by an options fingerprint — same
  handler function references mean the same fingerprint, which means no unnecessary full rebuilds.

## Pitfalls

These are the things that tend to bite people:

- `oldEndOffset` is exclusive. Off-by-one errors here will silently trigger a fallback.
- Offsets are JavaScript string offsets (UTF-16 code units). If you're bridging from a native editor that uses byte
  offsets or Unicode scalar values, you'll need to convert.
- `edit.newText` must match `newSource` at `startOffset`, otherwise you'll get `EDIT_TEXT_MISMATCH` back. This is the
  most common mistake — usually it means `newSource` was built with a stale version of the document.
- Raw/block forms depend on real newlines. `"\\n"` is not the same as `"\n"` — this trips people up when constructing
  edits programmatically.

## Boundary Rules (internal updater)

If you're curious about how the incremental updater decides what to reparse, here are the rules. The update is
zone-bounded, not an arbitrary window reparse — this keeps things predictable.

1. **Initial dirty range (zone-level):**
    - `findDirtyRange` locates the dirty window in a single linear pass that simultaneously detects overlap and records
      the insertion index (fused into one traversal since 1.2.5, previously two separate scans).
    - If the edit overlaps existing zones, we start with "overlap range + one zone on the left + one zone on the right".
      The extra padding accounts for edits that change how adjacent zones parse (e.g., opening a new block form that
      swallows the next zone).
    - If the edit is a pure insertion with no overlap, we start from the insertion neighbors with a one-zone left
      lookbehind. The lookbehind matters because an insertion at a zone boundary can retroactively change how the
      preceding zone terminates.
2. **Right-boundary stabilization:**
    - After reparsing the dirty window, we check whether the reparsed end offset matches the current dirty-window end
      offset. If it doesn't, we expand right by one zone and try again. This repeats until stable or we hit EOF. The
      reason: some edits cause a cascade where the parser "eats into" the next zone before settling.
3. **Right-seam probe for reuse:**
    - Before stitching the right-side zones back in, we run a seam probe: re-parse a small window at the stitch boundary
      and compare the produced zone signatures against the old right-side zone signatures.
    - Signatures use bounded sampling hash (first/last 32 characters), making per-node comparison O(1) while catching
      most "same-length different-content" cases.
    - If the probe mismatches, the whole thing falls back to a full rebuild. Better safe than subtly wrong.
4. **Expansion budget guard:**
    - The stabilization loop tracks cumulative reparsed bytes (`2 × newSource.length` budget). Once that budget is
      exceeded, it bails out to a full `parseIncremental(...)` rebuild. This exists to prevent pathological cases where
      the dirty range keeps expanding until it's eaten the whole document — at that point you're better off just doing a
      full parse.
5. **Lazy delta shifting (1.2.4+):**
    - Right-side zones that pass the seam probe are no longer deep-copied with recursive position shifting.
    - Each zone stores a `pendingDelta` (the offset difference); node positions are materialized on first consumer
      access. This avoids doing O(n) work on every edit when nothing downstream is actually reading those positions yet.
    - Consecutive edits automatically stack deltas without intermediate materialization.
6. **Malformed-snapshot fallback:**
    - If the input snapshot looks unsafe (for example empty zones or broken tail coverage), the update falls back to a
      full rebuild. This is a safety net — if you hit it, something upstream is producing bad snapshots.

The practical takeaway: use `createIncrementalSession(...)` as your public integration path and let the updater handle
these decisions internally.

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
    IncrementalSessionApplyResult,
    IncrementalSessionApplyWithDiffResult,
    IncrementalSessionOptions,
    TokenDiffResult,
} from "yume-dsl-rich-text";
```

## Type Reference

Only a small set of incremental types are exported from the public surface. Session shapes should usually be inferred
from `createIncrementalSession(...)`, and the fine-grained diff fragment types are **intentionally not exported as
standalone root-level names**. That keeps the stable contract centered on `TokenDiffResult` instead of turning every diff
fragment into a long-term compatibility promise.

```ts
type DiffPatch = TokenDiffResult["patches"][number];
type DiffRange = TokenDiffResult["unchangedRanges"][number];
type DiffOp = TokenDiffResult["ops"][number];
```

In practice, you'll rarely need to declare any additional named session types because the session return values are
inferred automatically.

### `IncrementalEdit`

Represents one edit against the previous snapshot text (`doc.source`):

```ts
export interface IncrementalEdit {
    startOffset: number;
    oldEndOffset: number; // exclusive, in old source offsets
    newText: string;
}
```

The key thing here is that `startOffset` / `oldEndOffset` are offsets into the *old* text (
`session.getDocument().source`), and `newText` must match `newSource.slice(startOffset, startOffset + newText.length)`
for `applyEdit(...)` to accept it.

### `IncrementalDocument`

This is the cached structural snapshot:

```ts
export interface IncrementalDocument {
    source: string;
    zones: Zone[];
    tree: StructuralNode[];
    parseOptions?: IncrementalParseOptions;
}
```

Here's what each field gives you:

- `source`: the full text backing this snapshot.
- `tree`: the top-level `StructuralNode[]` with positions enabled (forced internally).
- `zones`: contiguous groups of `tree` built by `buildZones(tree)`.
- `parseOptions`: the internal parse-options snapshot carried forward across updates. One thing to be aware of: the
  option-compatibility fingerprint is maintained internally as non-public state.

### `IncrementalParseOptions`

This is the options type accepted by `parseIncremental(...)` / `createIncrementalSession(...)` /
`session.applyEdit(...)`:

```ts
export type IncrementalParseOptions = Omit<
    StructuralParseOptions,
    "trackPositions" | "baseOffset" | "tracker"
>;
```

What this means for you:

- `trackPositions` is always forced on for incremental paths — you can't disable it here.
- `baseOffset` / `tracker` are internal to incremental update slicing and aren't caller-provided.
- Keep your `handlers` reference stable across edits to improve incremental reuse.

### Session object

`createIncrementalSession(...)` returns a correctness-first session object that keeps an internal snapshot and exposes:

- `getDocument(): IncrementalDocument` — read the current snapshot.
- `applyEdit(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)` — apply one edit and advance.
- `applyEditWithDiff(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)` — apply one edit, advance, and return `diff`.
- `rebuild(newSource: string, options?: IncrementalParseOptions): IncrementalDocument` — force a full rebuild.

One thing to note: `applyEdit(...)` returns a structured result (`doc`, `mode`, optional `fallbackReason`) instead of
throwing on normal validation mismatches. And `rebuild(...)` force-replaces the snapshot via full
`parseIncremental(...)`.

### `applyEdit` mode values

`result.mode` tells you what actually happened:

- `"incremental"`: the session advanced through the incremental path.
- `"full-fallback"`: the session rebuilt from `newSource` on this call.

### `strategy` values

`sessionOptions.strategy` controls the session's update policy:

- `"auto"`: adaptive policy (may choose full rebuild for large edits or cooldown windows).
- `"incremental-only"`: attempt incremental update first, fall back to full only on failure.
- `"full-only"`: always full rebuild.

### `fallbackReason` values

`result.fallbackReason` is present only when `mode === "full-fallback"`. Here are the possible values:

- `INVALID_EDIT_RANGE`: offsets are invalid against old `doc.source`.
- `NEW_SOURCE_LENGTH_MISMATCH`: `newSource.length` doesn't match applying edit delta.
- `EDIT_TEXT_MISMATCH`: `edit.newText` doesn't match `newSource` at `startOffset`.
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
    softZoneNodeCap?: number;
}
```

These are the knobs used by the `"auto"` strategy; see the defaults table above for behavior.

`softZoneNodeCap` controls the internal zone builder's soft splitting threshold — consecutive non-breaker nodes
exceeding this count are split into separate zones. Default is `64`. For pure-inline documents, this parameter
determines zone granularity and directly affects incremental reuse. Minimum effective value is 2 (clamped internally).

### `applyEdit` result fields

`applyEdit(...)` returns an object with these fields:

- `doc`: the updated current snapshot after the call.
- `mode`: `"incremental"` or `"full-fallback"`.
- `fallbackReason`: present only when `mode === "full-fallback"`.

### `applyEditWithDiff` result fields

`applyEditWithDiff(...)` returns `IncrementalSessionApplyWithDiffResult`, which expands to:

- `diff: TokenDiffResult`

`TokenDiffResult` contains:

- `isNoop`: whether this edit produced no structural token changes (`patches` and `ops` are both empty)
- `patches`: top-level token-index patches, potentially split into multiple segments
- `unchangedRanges`: top-level unchanged islands
- `ops`: path-aware structural operations; most consumers can dispatch on `kind` directly, and if you do need the element
  type, prefer `TokenDiffResult["ops"][number]` over relying on extra root-level fragment exports
- `dirtySpanOld` / `dirtySpanNew`: old/new source-coordinate dirty spans
