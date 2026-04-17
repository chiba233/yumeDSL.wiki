# Version Semantics Notes

[Incremental Parsing](en-Incremental-Parsing) | [Linear-Time Complexity](en-Linear-Time-Complexity) | [Home](Home)

This page collects **version-specific semantic or observable behavior changes**.

It does not repeat the full API reference. Field signatures, usage details, and complexity derivations still live on their topic pages. This page focuses on:

- behavior differences that matter when upgrading
- contract changes across versions of the same public API
- user-visible recovery / degradation differences outside fully valid input

---

## Compatibility notes

These are upgrade-sensitive notes that are often asked about even when they are not specific to incremental parsing. For the API details, jump to the linked wiki pages:

| Topic | Since | Notes |
|-------|-------|-------|
| Same tag name supports both inline + block/raw | `1.0.7+` | See [DSL Syntax](en-DSL-Syntax) / [Writing Tag Handlers](en-Writing-Tag-Handlers) |
| `createParser` partial-override deep merge | `1.0.11+` | See [API Reference](en-API-Reference) / [DslContext](en-DslContext) |
| `declareMultilineTags` supports inline form (`MultilineForm: "inline"`) | `1.0.14+` | See [Handler Helpers](en-Handler-Helpers) |
| Implicit inline shorthand `name(...)` | `1.3.0+` | See [DSL Syntax](en-DSL-Syntax) / [Error Handling](en-Error-Handling) |

---

## `onError` version semantics (`1.1.x`)

This is a compatibility note, not a performance note. The summary below compares the same fixture set across `parseRichText`, `stripRichText`, and `parseStructural`, looking only at the error-code sequence delivered to the `onError` callback.

| Behavior group | Versions |
|----------------|----------|
| A | `1.1.0`, `1.1.5` |
| B | `1.1.1` |
| C | `1.1.2`, `1.1.3`, `1.1.4` |

So `onError` semantics inside `1.1.x` did not evolve monotonically. There were at least two behavior drifts. Compatibility checks now use `1.1.2` / `1.1.3` / `1.1.4` as the `onError` baseline.

The practical differences can be summarized in three lines:

- `1.1.0` and `1.1.5` form one group: on `parseRichText` / `stripRichText` they more readily report block-degrade paths as `INLINE_NOT_CLOSED`, while on `parseStructural` they also miss a set of unclosed-tag / recovery-path errors
- `1.1.1` is its own group: compared with `1.1.2` to `1.1.4`, it does not report `BLOCK_CLOSE_MALFORMED` for the "[Block/Unknown] text mixed with unknown block" class
- `1.1.2` / `1.1.3` / `1.1.4` form one group: those three versions share the same `onError` semantics, and that group is now treated as the compatibility baseline

---

## Incremental parsing / diff timeline

| Version | What changed | Integration impact |
|---------|--------------|--------------------|
| `1.2.0` | Introduced `parseIncremental` plus low-level update helpers | Incremental structural cache first appeared |
| `1.2.1` | Added `createIncrementalSession(...)` + adaptive auto strategy | Session-first integration became recommended |
| `1.2.2` | Added right-reuse seam probe, option fingerprint checks, internal rebuild accounting | Behavior became safer but more conservative |
| `1.2.3` | Removed low-level updater exports, trimmed session-only types | Public integration is session-first |
| `1.2.4` | Right-side lazy delta shifting; bounded signature sampling; zone splitting for pure-inline (`softZoneNodeCap`); low-zone guard | Head-of-file edit performance greatly improved; pure-inline documents benefit from incremental |
| `1.2.5` | `cloneParseOptions` deferred; full-rebuild reuses position tracker; `findDirtyRange` fused into a single pass | Reduced constant overhead on full-rebuild paths |
| `1.3.8` | Added `applyEditWithDiff(...)`; multi-island diff; path-aware `ops` | Callers can consume structural diffs directly |
| `1.3.9` | Added `TokenDiffResult.isNoop`; clarified empty-tree no-op semantics for conservative diff | Callers can distinguish "edit happened but structure did not change" from an ordinary non-empty diff |
| `1.4.0` | Incremental APIs are documented as a stable integration surface; session fallback and diff expectations are versioned as stable behavior; default session diff now uses hard budgets plus dirty-window-localized refinement | Existing `1.3.x` integrations can upgrade directly to `1.4.x`, but should treat session-first behavior as the stable contract; worst-case diff now coarsens earlier by default |
| `1.4.1` | Deep malformed inline edits no longer fall onto an extremely slow EOF-recovery path; EOF recovery semantics are unified across full parse / dirty-window reparse / seam probe | Editor-style deletion of many trailing `)$$` closers no longer tends to stall; whole-document and incremental recovery behavior now stay aligned |

---

## Public type-surface changes

This section tracks upgrade notes where runtime behavior may be unchanged, but the exported TypeScript surface becomes stricter or more explicit.

### `1.3.0`: shorthand-related public types entered the surface

Starting in `1.3.0`, the public type surface gained shorthand-related entry points:

```ts
type InlineShorthandOption = boolean | readonly string[];

interface ParseOptions {
    implicitInlineShorthand?: InlineShorthandOption;
}
```

Structural nodes also expose shorthand origin explicitly:

```ts
interface InlineNode {
    implicitInlineShorthand?: boolean;
}
```

### Integration impact

- `name(...)` is no longer just an internal parser detail; it becomes caller-visible and configurable
- if you consume `StructuralNode`, your code should accept `implicitInlineShorthand: true` on inline nodes starting from `1.3+`
- if you wrap `ParseOptions` in your own types, `implicitInlineShorthand` should be included

### `1.3.0`: shorthand-specific error code entered the public error surface

Starting in `1.3.0`, the exported error-code set also gained:

```ts
type ErrorCode =
    | "SHORTHAND_NOT_CLOSED"
    | /* ...existing codes */;
```

Its semantics are:

- it is specific to implicit inline shorthand (`name(...)`) being left unclosed
- it does not replace `INLINE_NOT_CLOSED` for the full inline form
- so `name(unclosed` and `$$name(unclosed` now surface as **different error codes**

If your integration:

- exhaustively matches `ErrorCode`
- records / serializes parse errors
- pattern-matches `onError`

then upgrading to `1.3+` should include `SHORTHAND_NOT_CLOSED` in that handling.

### `1.2.3`: low-level updater exports are no longer part of the root public type surface

Starting in `1.2.3`, the public integration surface is intentionally session-first:

- `parseIncremental(...)`
- `createIncrementalSession(...)`
- the session result types around them

So if older code depended on root-level low-level updater helpers or their companion types, upgrading to `1.2.3+` means moving to the session API model instead of continuing to type against manual low-level update flows.

### `1.3.8`: `applyEditWithDiff(...)` upgraded to a structured diff payload

Starting in `1.3.8`, the public type surface gained a full set of diff types instead of only root-level patch ideas:

- `IncrementalSessionApplyWithDiffResult`
- `TokenDiffResult`
- `StructuralDiffOp`
- `StructuralDiffPath`
- `StructuralDiffPathSegment`

The most visible consequence is:

- `applyEditWithDiff(...)` no longer returns only `patches` / `unchangedRanges`
- it also returns `ops` for nested `args` / `children` / text / raw-content updates

### `1.3.9`: `TokenDiffResult` added `isNoop`

Starting in `1.3.9`:

```ts
interface TokenDiffResult {
    isNoop: boolean;
}
```

That directly affects downstream typing:

- older code had to infer the no-op case from `patches.length === 0 && ops.length === 0`
- newer code can branch explicitly on `diff.isNoop`

If your integration wraps diff payloads in its own types, serialized protocol, or UI state machine, this field should be accounted for.

### `1.4.0`: session diff configuration entered the public type surface

Starting in `1.4.0`, `IncrementalSessionOptions` gained:

```ts
interface IncrementalSessionOptions {
    diff?: IncrementalDiffRefinementOptions;
}
```

and the public type surface added:

```ts
interface IncrementalDiffRefinementOptions {
    refinementDepthCap?: number;
    maxComparedNodes?: number;
    maxAnchorCandidates?: number;
    maxOps?: number;
    maxSubtreeNodes?: number;
    maxMilliseconds?: number;
}
```

This means the budgeted refinement behavior of `applyEditWithDiff(...)` is no longer just an internal implementation detail; it is now part of the caller-visible configurable type surface.

### `1.4.x`: `IncrementalDocument.zones` / `tree` are now `readonly`

In the current `1.4.x` line, these fields are typed as:

```ts
interface IncrementalDocument {
    zones: readonly Zone[];
    tree: readonly StructuralNode[];
}
```

### Integration impact

- **No runtime semantic change**: this does not newly forbid mutation at runtime; it makes the intended snapshot semantics explicit in the public type surface.
- **Stricter compile-time contract**: TypeScript code that directly mutates `doc.zones` / `doc.tree` may now fail to compile.
- **Recommended usage**: treat them as read-only snapshots; if you need local transformation, copy them into your own array first.

### Highest-priority type checks during upgrade

When upgrading, these are the most important type-surface checks:

1. whether you still depend on pre-`1.2.3` low-level updater exports/types
2. whether your code accepts `1.3.8+` `diff.ops`
3. whether your code accepts `1.3.9+` `diff.isNoop`
4. whether `1.4.0+` `sessionOptions.diff` / per-call `diffOptions` should be exposed in your own config layer
5. whether any code still mutates `IncrementalDocument.tree` / `zones` directly

---

## `1.4.1`: EOF recovery for unclosed inline input

`1.4.1` changes one very specific but editor-relevant recovery behavior:

- the input reaches EOF with an unclosed inline tag
- some inner content has already been parsed successfully
- older recovery tended to merge the remaining tail back into one text node
- now the already-parsed tail content is preserved instead of being merged back into the innermost unclosed tag head

### Observable difference (more complete EOF-unclosed inline examples)

| Input | Old | New |
|-------|-----|-----|
| `$$bold(hello` | `text("$$bold(hello")` | `text("$$bold("), text("hello")` |
| `$$bold($$italic(hello` | `text("$$italic(hello")` | `text("$$italic("), text("hello")` |
| `$$bold($$italic($$code(x` | `text("$$code(x")` | `text("$$code("), text("x")` |
| `$$bold(hello $$italic(world` | `text("$$bold(hello "), text("$$italic(world")` | `text("$$bold("), text("hello "), text("$$italic("), text("world")` |
| `$$bold(a $$italic(b $$code(c)$$ d` | `text("$$bold(a "), text("$$italic(b "), inline(code, 1ch), text(" d")` | `text("$$bold("), text("a "), text("$$italic("), text("b "), inline(code, 1ch), text(" d")` |
| `$$bold(text)$$$$italic(unclosed` | `inline(bold, 1ch), text("$$italic(unclosed")` | `inline(bold, 1ch), text("$$italic("), text("unclosed")` |

### What this means

- **No change for valid input**: this only affects EOF recovery when an inline tag is left unclosed.
- **Finer-grained recovery**: already-parsed tail content is no longer collapsed back into the innermost unclosed tag head.
- **Full / incremental consistency**: the important `1.4.1` change is that whole-document and incremental recovery now use the same semantics.

### Upgrade note

If your integration asserts the exact recovery tree shape for **invalid input** (for example editor fixtures, recovery snapshots, or compatibility layers that depend on "merge the whole tail into one text node"), re-check those assertions when upgrading to `1.4.1`.

If you only rely on valid-input semantics, or you treat invalid input merely as a transient editing state, you usually do not need any change.
