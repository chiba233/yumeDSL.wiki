# Linear-Time Complexity

[Home](Home) | [Performance](en-Performance) | [Source Position Tracking](en-Source-Position-Tracking)

This page explains why both `parseStructural` and `parseRichText` run in **Θ(n)** time, what _n_
means, and what controls the hidden constant factor in practice.

The first two sections give a quick visual tour — a pipeline diagram and a worked example —
before the formal argument. Readers who only want intuition can stop after the tour.

---

## Quick tour 1: full pipeline

The diagram below lists every step `parseRichText("...", options)` actually takes,
based on the current implementation in parse.ts / resolveOptions.ts / structural.ts /
scanner.ts / render.ts / builders.ts. No ellipses, no "and so on" — every function
named here corresponds to a locatable piece of source.

```mermaid
flowchart TD
  A[text + ParseOptions] --> B[parseRichText parse.ts]
  B --> C{empty text?}
  C -->|yes| Z[return empty array]
  C -->|no| D[resolveParsePipelineBase parse.ts]

  subgraph BASE[Base Resolve]
    D --> D1[buildGatingContext resolveOptions.ts]
    D --> D2[resolveBlockTags parse.ts]
    D --> D3[resolveBaseOptions resolveOptions.ts]
    D3 --> D4[resolve syntax/tagName/tracker]
  end

  D --> E[createId seed or options.createId]
  E --> F[createRenderContextFromBase parse.ts]
  F --> G[withLegacyAmbientState compat wrapper]
  G --> H[parseStructuralWithResolved structural.ts]

  subgraph STRUCT[structural.ts main path]
    H --> H1[parseNodesWithFactory]
    H1 --> H2[prepare syntax closures]
    H2 --> H3[stack = makeFrame root]
    H3 --> H4[while stack.length > 0]
    H4 --> H4A[A frame-finish branch]
    H4 --> H4B[B escape branch]
    H4 --> H4C[C inline argClose branch]
    H4 --> H4D[D unexpected endTag branch]
    H4 --> H4E[E args separator branch]
    H4 --> H4F[F tag-head branch]
    H4 --> H4G[G inline parenDepth branch]
    H4 --> H4H[H text fallback branch]
    H4F --> H5[getTagCloserType]
    H5 --> H6[findTagArgClose scanner.ts]
  end

  H1 --> I[StructuralNode array]

  subgraph SCAN[scanner.ts helpers]
    I --> I1[findBlockClose]
    I --> I2[findRawClose]
    I --> I3[findInlineClose compat-only]
  end

  I --> J[renderNodes render.ts]
  J --> J1[explicit stack traversal]
  J1 --> J2[mergeTextToken / handler dispatch]
  J2 --> J3[materializeTextTokens builders.ts]
  J3 --> J4[WeakSet hit => skip repeated materialization]
  J4 --> K[TextToken array]
```

### Full node guide (no abbreviation)

The chart maps to concrete execution stages as follows:

1. **Entry stage (`parse.ts`)**
   - `parseRichText(text, options)` first runs an empty-string short-circuit.
   - Non-empty input enters `resolveParsePipelineBase(text, options)`.
   - `createId` is resolved (`options.createId` or default `rt-${seed++}`).
   - `createRenderContextFromBase(...)` builds render context.
   - `withLegacyAmbientState(...)` wraps the structural + render pipeline for legacy ambient compatibility.

2. **Base resolve stage (`parse.ts` + `resolveOptions.ts`)**
   - `buildGatingContext(handlers, allowForms)` splits handlers by form and prepares gating indices.
   - `resolveBlockTags(gating.handlers, options.blockTags)` derives block-tag lookup and applies explicit overrides.
   - `resolveBaseOptions(text, options)` resolves final `syntax` / `tagName` / `tracker`.

3. **Structural entry (`structural.ts`)**
   - `parseStructuralWithResolved(...)` calls `parseNodesWithFactory(...)`.
   - `parseNodesWithFactory` initializes closure-local syntax tokens and helper functions.
   - The parser uses an explicit `stack = [makeFrame(root)]` and iterates with `while (stack.length > 0)`.

4. **Structural main-loop branches (`A` to `H`)**
   - `A` frame done: flush/pop/complete child or return root.
   - `B` escape sequence: emit `escape` node and advance.
   - `C` inline argClose: local `)` handling with `parenDepth` + suffix checks (`)$$` / `)%` / `)*`).
   - `D` unexpected `endTag` in non-inline frame.
   - `E` args separator (`tagDivider`) handling.
   - `F` tag-head detection + form decision via `getTagCloserType` (`findTagArgClose` entry).
   - `G` bare `(` tracking inside inline frames (`parenDepth++`).
   - `H` fallback text append.

5. **Scanner helper stage (`scanner.ts`)**
   - `findTagArgClose` for form decision.
   - `findBlockClose` for block close boundary.
   - `findRawClose` for raw close boundary.
   - `findInlineClose` remains compatibility path.

6. **Render stage (`render.ts` + `builders.ts`)**
   - `renderNodes(...)` uses explicit-stack traversal over structural nodes.
   - Node dispatch handles `text` / `escape` / `inline` / `raw` / `block` with handler calls.
   - `appendToken` merges adjacent text tokens.
   - `materializeTextTokens(...)` uses `WeakSet(materializedArrays)` to skip repeated subtree materialization.

7. **Output stage**
   - `parseRichText(...)` returns `TextToken[]`.
   - `parseStructural(...)` returns `StructuralNode[]` at structural stage exit.

Three places in this diagram are worth a second look — they are exactly the spots
that turned the pre-1.1.2 O(n²) into Θ(n):

- **Branch C (inline argClose) is fully resolved inside the main loop.** When it
  sees `)`, it uses `parenDepth` together with the suffix (`$$` / `%` / `*`) to
  decide on the spot whether this is an inline close, a raw form, or a block form.
  There is no "scan ahead again to find the closer" step. Before 1.1.2 this used
  to call `findInlineClose` / `findTagArgClose`, re-sweeping the tail at every
  inline level — that was O(n·d) at depth _d_.
- **`findTagArgClose` in Branch F still exists**, but it only runs once at the
  moment a new tag header appears, to decide its form. Total calls ≤ number of
  tag headers ≤ O(n), and each call is itself a single forward sweep, so the
  whole thing stays linear.
- **The render-layer WeakSet dedup** guarantees each `TextToken[]` subtree is
  fully materialized at most once. Even if a handler calls `materializeTextTokens`
  on the same children multiple times, the second call returns immediately
  instead of re-walking the subtree.

If you want to see how this diagram plays out on a concrete input step by step,
read on to "Quick tour 2".

---

## Quick tour 2: a per-iteration worked example

To avoid hand-waving with ellipses, the table below lists **every iteration** of
the `parseNodesWithFactory` main loop. The input simultaneously exercises a tag
header, an inline nesting, plain text, and the inline-close cascade (n = 23):

```text
index: 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22
char : h  i        $  $  b  (  w  o  $  $  i  (  r  l  d  )  $  $  )  $  $  !
```

Relevant tokens under the default syntax: `tagPrefix = "$$"`, `tagOpen = "("`,
`tagClose = ")"`, `endTag = ")$$"` (length 3). The inline frame's close detection
first matches `tagClose` and then matches `endTag` starting at the same `i`
(structural.ts:539, :549).

Initial state: `stack = [root]`, where root is built by
`makeFrame(text, 0, false, 0)` with `textEnd = 23` and `closingEndTag = null`.

Legend for the table:

- **frame** is the top of the stack (`b` / `i` denote inline child frames named by their
  `tag`; `R` is the root).
- **stack** shows the entire stack at the start of the iteration (top on the right).
- **i₀ → i₁** is `frame.i` before and after the iteration.
- **branch** identifies the source-level branch actually taken (line numbers are
  current structural.ts).
- **buf / nodes** is the cumulative state of *that frame* after this iteration.

| #  | frame | stack       | i₀ → i₁ | branch taken (line)                                                                                                                                                                                                                                                                                                                                                                                                                                                              | accumulated state of this frame                                                                  |
|----|-------|-------------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| 1  | R     | [R]         | 0 → 1   | frame not done (488) → escape miss (518) → closingEndTag === null, skip inline argClose block (535) → unexpected endTag miss (non-inline branch) → readTagStartInfo miss → appendBuf                                                                                                                                                                                                                                                                                              | R.buf = "h"                                                                                      |
| 2  | R     | [R]         | 1 → 2   | same path as #1, appendBuf                                                                                                                                                                                                                                                                                                                                                                                                                                                       | R.buf = "hi"                                                                                     |
| 3  | R     | [R]         | 2 → 3   | same as above, appendBuf                                                                                                                                                                                                                                                                                                                                                                                                                                                         | R.buf = "hi "                                                                                    |
| 4  | R     | [R]         | 3 → 7   | escape miss → closingEndTag null → unexpected endTag miss → `readTagStartInfo` matches `$$b(`: tagPrefix `$$` at 3, name `b` at 5, tagOpen `(` at 6. Then `getTagCloserType` → `findTagArgClose` decides this is the inline form → `tryPushInlineChild` (453): flushBuffer pushes [0,3) as text node "hi " into R.nodes, builds child frame `b` and pushes it; child has `b.i = info.argStart = 7`, `b.closingEndTag = ")$$"`, `b.tagStartI = 3`, `b.argStartI = 7`. Stack top is now `b`; next iteration starts on `b`. | R.nodes = [text "hi "]; R.buf cleared                                                            |
| 5  | b     | [R, b]      | 7 → 8   | escape miss → closingEndTag !== null enters inline argClose block (535): startsWith(")", 7) → false → readTagStartInfo at 7 → 'w' is not tagPrefix → falls through to inline frame's `tagOpen` counter branch (`startsWith("(", 7)` → false) → appendBuf                                                                                                                                                                                                                          | b.buf = "w"                                                                                      |
| 6  | b     | [R, b]      | 8 → 9   | same path as #5, appendBuf                                                                                                                                                                                                                                                                                                                                                                                                                                                       | b.buf = "wo"                                                                                     |
| 7  | b     | [R, b]      | 9 → 13  | escape miss → tagClose ")" miss → readTagStartInfo matches `$$i(`: tagPrefix at 9, name `i` at 11, tagOpen at 12. `getTagCloserType` → `findTagArgClose` decides inline → `tryPushInlineChild`: flushBuffer pushes "wo" as text node into b.nodes; pushes child frame `i` with `i.i = 13`, `i.closingEndTag = ")$$"`, `i.tagStartI = 9`, `i.argStartI = 13`                                                                                                                          | b.nodes = [text "wo"]; b.buf cleared                                                              |
| 8  | i     | [R, b, i]   | 13 → 14 | escape miss → tagClose ")" at 13 miss → readTagStartInfo at 13 → 'r' is not tagPrefix → tagOpen "(" miss → appendBuf                                                                                                                                                                                                                                                                                                                                                              | i.buf = "r"                                                                                      |
| 9  | i     | [R, b, i]   | 14 → 15 | same as #8, appendBuf                                                                                                                                                                                                                                                                                                                                                                                                                                                            | i.buf = "rl"                                                                                     |
| 10 | i     | [R, b, i]   | 15 → 16 | same as #8, appendBuf                                                                                                                                                                                                                                                                                                                                                                                                                                                            | i.buf = "rld"                                                                                    |
| 11 | i     | [R, b, i]   | 16 → 19 | escape miss → tagClose ")" at 16 hits (539), i.parenDepth === 0 → enters endTag check (549): startsWith(")$$", 16) → chars 16,17,18 = `)$$` → true → inline close path: flushBuffer pushes "rld" as text node into i.nodes → `stack.pop()` → `completeChild(i)`: closeStart = 16, nextI = closeStart + endTag.length = 19, pushes `factory.inline("i", i.nodes, meta)` into `b.nodes` and sets `b.i = 19`. Stack top returns to `b`. | frame `i` is gone; b.nodes = [text "wo", inline "i"(...)]                                        |
| 12 | b     | [R, b]      | 19 → 22 | escape miss → tagClose ")" at 19 hits, b.parenDepth === 0 → endTag check: chars 19,20,21 = `)$$` → true → inline close: flushBuffer (b.buf empty, no-op) → pop → completeChild(b): closeStart = 19, nextI = 22, pushes `factory.inline("b", b.nodes, meta)` into R.nodes and sets R.i = 22                                                                                                                                                                                          | frame `b` is gone; R.nodes = [text "hi ", inline "b"(...)]                                        |
| 13 | R     | [R]         | 22 → 23 | escape miss → closingEndTag null, skip inline argClose block → unexpected endTag miss → readTagStartInfo miss → appendBuf                                                                                                                                                                                                                                                                                                                                                          | R.buf = "!"                                                                                      |
| 14 | R     | [R]         | 23      | `frame.i >= frame.textEnd` (488) hits → flushBuffer pushes "!" as text node into R.nodes → pop → returnKind === null → `return frame.nodes`                                                                                                                                                                                                                                                                                                                                       | R.nodes = [text "hi ", inline "b"(...), text "!"]                                                |

The main loop runs **14 iterations total** to consume 23 source positions plus
2 inline pops. You can verify:

- **Char-consuming iterations** (#1–#3, #5–#6, #8–#10, #13) = 9, exactly matching
  the 9 plain text characters `h i ␠ w o r l d !`. Each one strictly advances `i`
  by 1.
- **Tag-header jump iterations** (#4, #7) = 2. Each one lets the parent frame jump
  `i` past an entire `$$X(` header (4 characters) in one step. Those 4 positions
  are then consumed by the child frame in its own subsequent scanning — so at the
  final-frame level every position still belongs to exactly one frame.
- **Inline-close iterations** (#11, #12) = 2. Each one advances `i` past `)$$`
  (3 characters); again, those 3 positions are accounted for in the parent frame
  as parent-frame consumption, with no overlap across frames.
- **Frame-done iteration** (#14) = 1, no character consumed.

Add up "the 4-character jump when the parent pushes a child" with "the child's own
subsequent character-by-character scan", and every source position is consumed by
exactly one frame at the final-frame level. This is the invariant the formal
section below proves rigorously.

### Helper-scan inventory for the same input

Outside the main loop, this input triggers the following helper scans (all from
scanner.ts, **only at root/block level**):

| call site                  | start | end | scanned interval | length |
|----------------------------|-------|-----|------------------|--------|
| `findTagArgClose` (#4)     | 7     | 19  | [7, 19)          | 12     |
| `findTagArgClose` (#7)     | 13    | 16  | [13, 16)         | 3      |

The second `findTagArgClose` runs in a deeper context (frame `b` is already an
inline child), but the caller is **not** the inline frame itself — it is
`getTagCloserType` doing a one-shot form decision for the **new tag** `$$i(`.
Physically that call is nested inside an inline frame, but semantically it is
still root/block-level form detection because `getTagCloserType` only fires when
`readTagStartInfo` first encounters a new tag header. That is a fundamentally
different cost model from "rescan the closer at every inline nesting level":
the former costs O(number-of-tag-headers), the latter costs O(depth · n) and
gave the old O(n²).

Helper scans cover 12 + 3 = 15 characters total, partially overlapping with the
23 positions consumed by the main loop. Total work stays inside
`n + Σ(helper-scan lengths) = O(n)`, matching the closed-form bound
`T_structural(n) ≤ k·n + s·n` from the "Formal upper bound → Per-iteration work"
subsection below.

### Key observations

1. **`i` is strictly monotonic.** Across all 14 iterations `frame.i` either stays
   the same (frame-done pop in #14) or strictly increases. No branch ever rewinds
   `i`.
2. **Inline close needs no lookahead.** At #11 / #12, after seeing `)`, the parser
   does **one extra** `startsWith(")$$", i)` check and that completes the form
   decision — `findInlineClose` is never called. This is the change that took
   inline nesting from O(n·d) down to O(n) in 1.1.2.
3. **Helper scans are enumerable.** This input produces only 2 `findTagArgClose`
   calls — independent of inline nesting depth. They are triggered by the
   root/block-level form-decision path, not by "one rescan per inline level".
   That is the structural reason the asymptotic bound stays linear.

Stretch this table out to n = 200,000 and both the iteration count and the total
helper-scan coverage grow linearly — which is exactly what the formal section
below proves rigorously.

---

## Core claim

Since `1.1.2`, both parser entry points have a worst-case **Θ(n)** time complexity:

| API               | Worst-case | Reason                                                                                                                                             |
|-------------------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `parseStructural` | Θ(n)       | Single scan pointer `i` in a `while` main loop; no per-level rescan                                                                                |
| `parseRichText`   | Θ(n)       | `parseStructural` Θ(n) + render traversal Θ(n) = Θ(n); if handlers further call materialization helpers, those additional steps also remain linear |

### What changed in 1.1.2

Two independent O(n²) bottlenecks were eliminated:

1. **Structural layer — inline forward scan removed.**
   Before `1.1.2`, every inline nesting level called `findInlineClose` / `findTagArgClose`
   (scanner.ts) to pre-scan forward for the matching close. With _d_ nesting levels each scanning
   ~n characters, the worst case was O(n·d) = O(n²).

   Now: inline child frames track a `parenDepth` counter (structural.ts, main loop) and check for
   `)$$` / `)%` / `)*` at the current scan position — the comment at the push site says
   _"不需要预扫 findTagArgClose … 纯 inline 深嵌套保持 O(n)"_. The old `findInlineClose` /
   `findTagArgClose` functions still exist in scanner.ts but are **only** called from
   `getTagCloserType` (root/block-level form detection) and `findBlockClose` (block-close boundary
   search); neither path is entered inside an inline frame.

2. **Render layer — `materializeTextTokens` re-traversal eliminated.**
   Each handler call used to recurse into the full subtree. A module-level `WeakSet`
   (`materializedArrays` in builders.ts) now marks processed arrays; subsequent calls hitting the
   same array skip recursion entirely (builders.ts line 83–86), collapsing O(n²) to O(n).

Both fixes are documented in the [Performance](en-Performance) deep-nesting section.

### Remaining forward scans

`getTagCloserType` still calls `findTagArgClose` at root/block level (structural.ts line 756) to
determine whether a tag is inline / raw / block form. This does **not** reintroduce O(n²) because:

- It runs once per tag at the top level or inside a block content frame — not per nesting level.
- `findBlockClose` (scanner.ts) internally handles nested block depth, skips inner raw spans via
  `findRawClose`, and skips inner inline spans via `findInlineClose`. Within a single
  `findBlockClose` call, the scan pointer still advances monotonically and does not reintroduce
  per-level backtracking rescans, so the total work of that call remains O(n).

---

## Formal upper bound

The intuition "every character is scanned once" needs a tighter statement. Here is the proof sketch,
derived directly from the source.

### Invariant: at the final parse-frame level, each source position is consumed by exactly one frame

The structural parser (`parseNodesWithFactory`) maintains an explicit `stack: ParseFrame[]`.
Each iteration of the main `while (stack.length > 0)` loop does exactly one of:

1. **Frame completion** — `frame.i >= frame.textEnd`: pops the frame (no character consumed).
2. **Character consumption** — all other branches: advances `frame.i` by ≥1.

Inline child frames start at `info.argStart` and share the parent's `textEnd`; when the child
completes, `completeChild` sets `parent.i = closeStart + endTag.length`, jumping past the child's
consumed range. Raw / block child frames operate on `[contentStart, closeStart)`, a non-overlapping
subrange. Therefore, **at the final parse-frame level inside `parseNodesWithFactory`**, each source
character position is consumed by exactly one frame.

Note: this statement does **not** include auxiliary boundary scans such as `findTagArgClose`,
`findBlockClose`, or `findInlineClose`. Those may access the same source again, but only add a
constant-factor linear overhead and do not change the Θ(n) result.

### Bounding main-loop iterations

For the main `while` loop inside `parseNodesWithFactory`:

- Character-consuming iterations ≤ n (at the final parse-frame level, each position is consumed once).
- Frame-completion iterations = number of pops = number of pushes.
  Each push corresponds to a syntactically valid tag head, so the number of pushes is also O(n).

Therefore, **the main loop itself** runs in O(n) iterations.

Adding root/block-level form detection and block/raw closing-boundary searches still gives:

```text
T_structural(n) ≤ C₁ · n
```

where `C₁` is a constant depending on the syntax token set, input shape, and implementation
branches, but independent of `n`.

### Bounding per-iteration work

Each iteration executes a fixed cascade of `startsWith` checks (detailed in the
[branch budget section](#per-character-branch-budget-k) below). With default syntax, the worst case
is _k_ ≈ 15 `startsWith` calls per iteration, each O(1) because all syntax tokens have fixed
length (1–3 chars).

In addition, root/block-level tags pay a one-time `findTagArgClose` forward scan to determine form.
That scan may overlap with the range later parsed by child frames, so the structural path cannot be
described literally as "every character is touched only once". However, these extra scans still
contribute only a constant-factor linear overhead and do not change the Θ(n) conclusion.

### Closed-form bound

Combining the components, we can write:

```text
T_structural(n) ≤ k · n + s · n
                = C₁ · n
```

where:

- `k` is the main-loop per-character branch budget (empirically about 3–15 under default syntax),
- `s` is the amortized constant from auxiliary scans such as root/block-level form detection and
  block/raw closing-boundary searches.

So `C₁ = k + s` is a constant that depends on the implementation and input shape, but not on `n`.

For the render layer, the core traversal (`renderNodes`) visits each `IndexedStructuralNode`
exactly once. If handlers further call `materializeTextTokens`, then under WeakSet-based skipping,
each `TextToken[]` subtree is fully materialized at most once.

Under a fixed handler implementation where single-handler output size remains linearly bounded by the
input, we have `nodes ≤ O(n)` and `tokens ≤ O(n)`, so:

```text
T_render(n) ≤ C₂ · n
```

Therefore:

```text
T_parseRichText(n) = T_structural(n) + T_render(n) ≤ (C₁ + C₂) · n = C · n
```

This gives the formal **T(n) ≤ C · n** bound.

---

## Worst-case input model

The constant _C_ is not uniform — different input shapes stress different branches. Here are the
three worst-case axes and the concrete inputs that maximize them.

### 1. Maximum branch density: escape-prefix spam

```text
\z\z\z\z\z\z\z\z\z\z...
```

Every `\` triggers the escape-prefix hit path. `readEscapedSequence` matches the escape char, then
checks all 9 `escapableTokens` in length-descending order (default syntax: `)$$`, `)%`, `)*`,
`%%`, `**`, `(`, `)`, `|`, `\`). Since `z` doesn't start any of them, all 9 miss. The `\` is
then treated as a plain character (not an escape). This is the input that maximizes
per-character branch count: **k ≈ 12–15** per position.

A valid escape like `\(\(\(\(...` matches `(` after 6 misses (the first 5 tokens plus `%%`/`**`
do not start with `(`), so the per-`\` cost is lower but still significant.

In both cases there is no rescan — the pointer still advances by at least 1 per iteration, so
total work remains linear.

### 2. Maximum stack depth: pure inline nesting

```text
$$a($$a($$a($$a($$a($$a(x)$$)$$)$$)$$)$$)$$
```

Each `$$a(` pushes one frame onto the explicit stack. With default syntax, minimum tag overhead is
4 chars (`$$` + 1 name char + `(`), so maximum stack depth ≤ n/4. Since `1.1.2`, the parser uses
an explicit array stack — not the call stack — so this is bounded only by heap memory. **No stack
overflow at any depth.**

The 50-million-layer stress test in the [Performance](en-Performance) page demonstrates this empirically.

### 3. Maximum form-detection overhead: root-level inline tags

```text
$$a(x)$$$$a(x)$$$$a(x)$$$$a(x)$$...
```

Every tag sits at root level, so each one triggers `getTagCloserType` → `findTagArgClose`. The
form-detection scan overlaps with characters later parsed by child frames, so those regions incur
an additional constant-factor linear overhead. This does not change the Θ(n) result.

### Combined worst case

No single input can maximize all three axes simultaneously (dense tags leave no room for escape
spam; deep nesting reduces root-level form-detection calls). The realized worst case is always a
trade-off among them, and the total stays within C · n.

---

## Per-character branch budget (_k_)

The main loop at each character position `i` executes a fixed cascade of checks. Here is the
exact sequence, counted from source (structural.ts line 484+):

| Step | Check                                                                        | Calls | When                                     |
|------|------------------------------------------------------------------------------|-------|------------------------------------------|
| 1    | Frame end: `frame.i >= frame.textEnd`                                        | 1 cmp | Always                                   |
| 2    | Escape: `readEscapedSequence` → `startsWith(escapeChar)`                     | 1     | Always                                   |
| 2b   | Escapable scan (only if escape char matches)                                 | ≤ E   | E = `escapableTokens.length` (default 9) |
| 3    | Inline argClose: `startsWith(tagClose)`                                      | 1     | Inline frame only                        |
| 3b   | Suffix: `startsWith(endTag)`, `startsWith(rawOpen)`, `startsWith(blockOpen)` | ≤ 3   | tagClose hit + parenDepth = 0            |
| 4    | Unexpected endTag: `startsWith(endTag)`                                      | 1     | Non-inline frame only                    |
| 5    | Separator: `startsWith(tagDivider)`                                          | 1     | `insideArgs` only                        |
| 6    | Tag head: `readTagStartInfo` → `startsWith(tagPrefix)` + char class checks   | 1+    | Always (if no earlier match)             |
| 7    | Paren tracking: `startsWith(tagOpen)`                                        | 1     | Inline frame, no tag match               |

**Totals by input class** (default syntax, E = 9):

| Input class                  | Typical _k_ | Path taken                                             |
|------------------------------|-------------|--------------------------------------------------------|
| Plain text (no syntax chars) | **3–4**     | escape miss → endTag miss → tagPrefix miss → appendBuf |
| Normal rich text             | **4–6**     | occasional tag hits add gating + form checks           |
| Dense inline                 | **5–8**     | frequent tagClose / tagPrefix checks per char          |
| Escape-prefix heavy          | **12–15**   | escape char hit → all E tokens scanned → fall through  |

So `T(n) = O(k · n)` with **k ≈ 3–15** depending on input shape. For the dominant real-world
case (normal rich text), k ≈ 4–6.

---

## Definition of _n_

```text
n = text.length          // UTF-16 code units
```

For ASCII DSL fixtures, bytes ≈ code units ≈ characters. The benchmark inputs:

| Benchmark group       | n       |
|-----------------------|---------|
| Full-document parse   | 204,803 |
| Position tracking     | 204,840 |
| Lightweight utilities | 200,067 |

For deep-nesting fixtures the test parameter is nesting depth _d_, but each layer adds a constant
number of source characters, so _n = c · d + O(1)_ and **Θ(n) = Θ(d)**.

---

## Empirical constants (v1.1.9)

Environment: Kunpeng 920 / aarch64 / Node v24.14.0. The numbers below were
re-run directly against the current workspace, and **all four cells come from
the same benchmark script** (`.tmp/bench-pos-single.mjs`) with identical
methodology:

- Input: fixed fixture, n = 204,803 bytes (~200 KB)
- Each cell = 20 **fresh cold-boot node processes**, run **strictly
  sequentially** with no concurrency, so JIT / heap state never leaks across
  trials
- Inside each process: 100 warmups (so V8 fully tier-ups the parser — anything
  less leaves the measurement bimodal because the optimization threshold may or
  may not have fired by call 31) → 15 measurement runs, take the **per-process
  median** as that process's representative sample
- The reported ms = arithmetic mean of the 20 per-process medians;
  ns/cu = ms × 10⁶ / n

### Full parse + position-tracking overhead (~200 KB, n = 204,803)

| API               | tracking off              | tracking on                | overhead |
|-------------------|---------------------------|----------------------------|----------|
| `parseRichText`   | 25.58 ms (124.9 ns/cu)    | 34.06 ms (166.3 ns/cu)     | +33.2%   |
| `parseStructural` | 17.75 ms (86.7 ns/cu)     | 22.61 ms (110.4 ns/cu)     | +27.4%   |

These are lower than the older "30.6 / 23.3 ms" wiki numbers for two reasons at
once: the current workspace is at 1.1.9, with several rounds of render /
scanner constant-factor wins on top of the version those older numbers came
from; and this methodology (100 warmup + 15-sample median × 20 cold processes)
is more stable than the old "3 warmup + 20 in-process samples for all 4 cases
in one process", where the in-process JIT state penalised whichever case ran
first. To reproduce, run `node .tmp/bench-pos-single.mjs <target>` directly.

### Lightweight utilities (~200 KB, n = 200,067)

Data represents the average of 5 independent process runs, each containing 50 internal samples.

| Operation         | Time     | Per unit                                         |
|-------------------|----------|--------------------------------------------------|
| `printStructural` | ~2.00 ms | ~10.0 ns/char — Θ(total node text size)          |
| `buildZones`      | ~0.74 ms | Θ(top-level nodes); 1,897 zones from 6,321 nodes |
| `walkTokens`      | ~0.50 ms | Θ(total tokens); 9,165 visits                    |

`buildZones` iterates only the top-level `StructuralNode[]` array (zones.ts), so its cost scales
with the number of top-level nodes, not with source length directly. The per-char figure
(~3.7 ns/char) is a derived number from this specific benchmark and should not be extrapolated to
inputs with different node-to-character ratios.

These constants are machine-specific and benchmark-specific; they are not comparable across groups.

### Stack safety notes for utility functions

The two parser entry points (`parseStructural`, `parseRichText`) and `materializeTextTokens` are
fully stack-iterative (explicit stack + `while` loop). **All** utility functions are now also
stack-iterative:

| Function          | Recursion style                           | Stack-safe? |
|-------------------|-------------------------------------------|-------------|
| `printStructural` | Iterative (explicit stack + `while` loop) | Yes         |
| `walkTokens`      | Iterative (explicit stack + `while` loop) | Yes         |
| `mapTokens`       | Iterative (explicit stack + `while` loop) | Yes         |

For typical document depths (hundreds of levels) this is not a concern. It will not overflow even
for pathological inputs in the tens-of-thousands range.

---

## What controls the constant factor

The complexity is always Θ(n), but the wall-clock time for a given _n_ depends on
**how much work each source character causes**. Four input-shape dimensions dominate:

### 1. Tag density

How often the scanner hits a tag prefix and enters open/close/gating logic.

| Input profile            | Effective multiplier |
|--------------------------|----------------------|
| Plain text / low DSL     | ~1×                  |
| Normal rich text         | ~1.5–3×              |
| Dense inline tags        | ~3–6×                |
| Dense inline + deep nest | ~4–8×                |

### 2. Output node density

More nodes per character → more object allocation, more `children` array work, more token
materialization on the `parseRichText` path.

The `flushBuffer` path in the structural scanner uses a segment-pair optimization: for the common
case of 1–2 text segments it concatenates directly without allocating a temporary array
(structural.ts lines 294–297). This keeps the per-flush constant low for typical inputs.

### 3. Tree shape: wide vs. deep

Dense siblings and deep chains have similar _n_ but different cache behavior and different
`children` attachment patterns. The [Performance](en-Performance) memory profile already shows this:
200 KB dense inline and 20k nested inline have different heap/RSS profiles at similar input scales.

### 4. API path

`parseRichText` = structural scan + render materialization, so its constant is always higher than
`parseStructural` on the same input.

---

## A more useful cost model

For engineering estimation, the total cost decomposes as:

```text
T ≈ α · n_chars + β · n_tags + γ · n_nodes + δ · depth_max
```

For `parseRichText`, add `+ ε · n_tokens`.

All these derived quantities are upper-bounded by `n_chars`, so the asymptotic class stays Θ(n).
But in practice **these are the knobs that determine fast vs. slow** for a given source length.

| Derived metric | What it captures                              |
|----------------|-----------------------------------------------|
| `n_chars`      | Baseline scan cost                            |
| `n_tags`       | Tag-prefix hits, open/close/gating branches   |
| `n_nodes`      | Object allocation, `children` arrays          |
| `depth_max`    | Explicit stack frame depth, cache locality    |
| `n_tokens`     | Render-layer materialization (rich text only) |

---

## Summary

> _n_ is always source length; what varies across inputs is the **per-character work density** —
> driven by tag density, node density, nesting depth, and the render path.


---

## Incremental parsing complexity (1.2.4+)

Sections 1.1–1.2.3 analyse the **initial** parse, which is always Θ(n).
Incremental parsing targets a fundamentally different cost model: after a
document has been parsed once, subsequent _edits_ should cost proportional to
the **changed region**, not the full document.

The entry point is `updateIncrementalInternal` (incremental.ts:898) for a
single-shot edit, or `createIncrementalSession` (incremental.ts:1063) for a
stateful editing session that wraps it with adaptive strategy gating.

**Variable definitions used throughout this section:**

| Symbol | Definition |
|--------|-----------|
| n | `newSource.length` — full document length after the edit |
| Δ | `edit.newText.length` — inserted text length |
| d_old | `edit.oldEndOffset - edit.startOffset` — deleted span in previous source |
| Z | number of zones in the previous snapshot (`prevZones.length`) |
| z_dirty | number of zones in the dirty range after expansion |
| H | total handler data size across `parseOptions.handlers` |
| W_dirty | character width of the dirty window (the reparsed slice) |

### Update pipeline decomposition

```mermaid
flowchart LR
    subgraph INCR["updateIncrementalInternal pipeline"]
        direction LR
        S1["① assertValidEdit<br/>O(Δ)"]
        S2["② fingerprint check<br/>O(H) / O(1)"]
        S3["③ zone guards<br/>O(1)"]
        S4["④ findDirtyRange<br/>O(Z)"]
        S5["⑤ reparseDirtyWindow<br/>≤ O(n)"]
        S6["⑥ seam probe<br/>O(W_probe)"]
        S7["⑦ deferShiftZone<br/>O(Z_right)"]
        S8["⑧ assemble<br/>O(Z)"]
        S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    end

    S3 -. "empty zones / low zone / tail gap" .-> FB["fullRebuild Θ(n)"]
    S2 -. "fingerprint mismatch" .-> FB
    S5 -. "budget exceeded" .-> FB
    S6 -. "signature mismatch" .-> FB
```

`updateIncrementalInternal` (incremental.ts:898–1006) executes a fixed sequence
of pipeline stages.  Each stage is analysed independently; no stage feeds back
into an earlier one.

#### 1. Edit validation — `assertValidEdit` (incremental.ts:809–833)

Three checks:
- Range bounds: O(1) comparisons.
- Expected-length: one subtraction + one addition → O(1).
- Text match: `newSource.slice(edit.startOffset, edit.startOffset + edit.newText.length)` produces a
  string of length Δ, then a `===` comparison of that string against `edit.newText` → **O(Δ)**.

```text
T_validate(Δ) = O(Δ)
```

#### 2. Fingerprint check — `buildParseOptionsFingerprint` (incremental.ts:258–280)

Hashes the `syntax` fields (8 keys → O(1)), `tagName` (2 function refs → O(1)),
and `allowForms` (array of length _k_ → O(k)).  The handlers fingerprint is
folded in via a single u32 feed per handler entry.

```text
T_fingerprint(H) = O(H)    where H = handler count + |allowForms| + |syntax keys|
```

For a _repeated_ call on the same `doc.parseOptions` object the result is
cached via `getCachedOptionsFingerprint` (WeakMap lookup → O(1)).
In the session path, options rarely change between edits, so the common case is
**O(1)**.

#### 3. Dirty range finding — `findDirtyRange` (incremental.ts:707–738)

Linear scan of `prevZones` to find the first zone whose range overlaps
`[edit.startOffset, edit.oldEndOffset)`.  The scan touches each zone at most
once → **O(Z)**.

After overlap detection the range is expanded by `LEFT_LOOKBEHIND_ZONES = 1`
(incremental.ts:327) on the left.  The right boundary is the last overlapping
zone.

```text
T_dirtyFind(Z) = O(Z)
```

#### 4. Dirty window reparse — `reparseDirtyWindowUntilStable` (incremental.ts:745–803)

This is the critical path.  The function parses the slice
`newSource[dirtyStartNew..dirtyEndNew]` and checks whether the right boundary
of the produced tree aligns with the old zone boundary.  If not, it expands
`dirtyTo` by one zone and re-parses the (now wider) window.

Each iteration:
- computes window boundaries → O(1)
- calls `parseWithPositions` on a window of width W_i → O(W_i)
- calls `buildZones` on the resulting tree → O(nodes in W_i)
- checks boundary stability → O(1)

In the worst case, expansion runs _k_ times with successive window widths
W_1, W_2, …, W_k.  Each W_i ≥ W_{i−1} because the window only grows.  The
cumulative reparsed byte count is therefore Σ_{i=1}^{k} W_i — a potential
O(k · W_k) quadratic term.

**But**: the cumulative budget guard (incremental.ts:774) enforces:

```text
cumulativeBudget = Math.max(newSource.length * 2, 1024)          // line 947
```

At line 774 the loop checks `nextCumulativeReparsedBytes > cumulativeBudget`.
Once exceeded, the function returns `budgetExceeded = true` immediately, and
`updateIncrementalInternal` falls back to `fullRebuild()` — which is a fresh
`parseIncremental(newSource)`, itself O(n) (proven in §1.2).

Therefore the total reparse work across **all** expansion iterations is bounded
by `min(2n, Σ W_i)`.  If the budget is reached, the subsequent full rebuild is
O(n).  In either path:

```text
T_reparse(n) ≤ O(n)
```

#### 5. Seam probe — `isSafeRightReuse` (incremental.ts:480–528)

Validates that the zones to the right of the dirty window can be reused without
re-parsing.  Detailed analysis follows in the next section.

#### 6. Lazy delta shifting — `deferShiftZone` per right zone (incremental.ts:993)

Each surviving right zone is wrapped with a deferred offset delta.  Per-zone
cost is O(1) (see §Lazy delta shifting cost model below).

```text
T_shift(Z_right) = O(Z − z_dirty)
```

#### 7. Document assembly (incremental.ts:993–1005)

```js
const nextRawZones = [...leftZones, ...dirtyZones, ...rightZones];
```

Three array spreads.  Total elements = Z_left + z_dirty_new + Z_right ≤ Z + z_dirty_new.
Since z_dirty_new ≤ Z and all zone counts ≤ Z + O(z_dirty_new):

```text
T_assemble(Z) = O(Z)
```

### Amortized reparse budget

This section proves the key invariant that prevents quadratic blowup in
`reparseDirtyWindowUntilStable`.

**Claim.**  The total number of source bytes reparsed across all expansion
iterations of a single `updateIncrementalInternal` call is at most 2n, where
n = `newSource.length`.

**Proof.**

1. The cumulative byte counter `cumulativeReparsedBytes` is initialised to 0
   at line 907 of `updateIncrementalInternal` (via the local variable).

2. Each iteration of `reparseDirtyWindowUntilStable` adds the current window
   width `reparsedWindowSize` to the counter (line 773).

3. Before parsing, the guard at line 774 checks:
   ```
   if (nextCumulativeReparsedBytes > cumulativeBudget) return { budgetExceeded: true, … }
   ```
   where `cumulativeBudget = Math.max(newSource.length * 2, 1024)` (line 947).

4. If the guard fires, the caller (`updateIncrementalInternal`, line 970)
   invokes `fullRebuild()`, which is a single full-document parse — O(n) by
   the analysis of §1.2.

5. If the guard never fires, the sum of all window widths is ≤ 2n.  Each
   window is parsed in O(W_i) time (linear-time parser, §1.2), so the total
   parse work is O(Σ W_i) ≤ O(2n) = O(n).

6. Therefore, regardless of whether the budget is exhausted:

```text
T_reparse(n) ≤ O(n)
```

**Worst-case trigger.**  The budget fires when every zone boundary in the dirty
window is "just unstable" — the right-boundary check at lines 791–793 fails
each time, forcing one more zone into the window.  Even in this pathological
case, the budget caps total work at 2n before falling back to a fresh O(n)
parse.  The combined cost is O(n) + O(n) = O(n). ∎

### Seam probe bounded cost

`isSafeRightReuse` (incremental.ts:480–528) re-parses a small window around
the seam (the boundary between dirty zones and reused right zones) and compares
the result against the old zones via structural signatures.

**Probe window width.**

```text
probeZoneCount      = min(RIGHT_REUSE_PROBE_ZONES, oldRightZones.length)
                    = min(2, oldRightZones.length)                     // line 491

probeWindowZones    = min(probeZoneCount + RIGHT_REUSE_PROBE_EXTRA_ZONES,
                          oldRightZones.length)
                    = min(probeZoneCount + 1, oldRightZones.length)    // line 493–495
```

So the probe covers at most **3 old zones** mapped to new-source offsets.
Let W_probe be the character width of those 3 zones in the new source.
The probe calls `parseWithPositions(newSource.slice(…), …)` on a slice of
length W_probe → O(W_probe) parse cost.

**Signature comparison cost.**

After parsing, the probe compares at most `probeZoneCount` (≤ 2) zones by
structural signature.  The signature budget is:

```text
RIGHT_REUSE_PROBE_SIGNATURE_NODE_BUDGET = 4096        // line 332
```

Initialised at line 510:
```js
const signatureBudget: SignatureBudget = { remaining: 4096 };
```

`nodeSignature` (incremental.ts:409–451) consumes 1 budget unit per node
(line 410).  If the budget reaches 0, signature computation returns `undefined`
and the probe bails — forcing a full rebuild.

Per node, `nodeSignature` calls `fnvFeedStringBounded` (hash.ts:36–49) which
touches at most `BOUNDED_HEAD + BOUNDED_TAIL = 64` characters regardless of
content length (hash.ts:34–35).  The remaining hash operations (`fnvFeedU32`,
`fnvInit`) are O(1).

```text
T_signature_per_node = O(1)           (bounded by 64-char window)
T_signature_total   ≤ O(4096) = O(1)  (constant budget)
```

Old-zone signatures are typically **cached** (WeakMap `zoneSignatureCache`,
incremental.ts:344) from the initial `parseIncremental` call (line 850), so
`zoneSignature(expected)` at line 521 is O(1).

**Probe reparse cost.**

W_probe spans at most 3 zone widths.  In the typical case, zones are much
smaller than n, so W_probe ≪ n.  However, in the degenerate case of very few,
very large zones, W_probe can approach n.

This is acceptable because the probe's reparsed bytes are **not** added to the
`cumulativeBudget` counter of `reparseDirtyWindowUntilStable` (it is tracked
separately as `probeSliceBytes`), but the full-rebuild fallback at line 989
exceeds O(n) for the reparse plus O(n) for the fallback rebuild:

```text
T_probe(n)  = O(W_probe) + O(1)
            ≤ O(n) + O(1)         (worst case)
            = O(n)
```

### Snapshot clone cost

`cloneParseOptions` (incremental.ts:173–199) deep-copies the parse options once
per `updateIncrementalInternal` invocation.

- Top-level spread: O(|fields|) = O(1) (fixed set of known keys).
- `cloneHandlersSnapshot` (incremental.ts:154–166): iterates handler keys and
  recursively deep-clones each handler's `data` property.
  Cost: O(H) where H = Σ (handler key count + nested data size).
- `allowForms` spread: O(|allowForms|), folded into H.
- `frozenSnapshots` WeakSet guard (line 179): if the options object has already
  been cloned and frozen, the function returns immediately → **O(1)**.

In the session path, if `options` is `undefined` (the common case — options
don't change between edits), `nextParseOptionsSnapshot` reuses `doc.parseOptions`
directly (line 916) — **no clone at all**.

```text
T_clone(H) = O(H)     per edit, where H is independent of n
```

### Lazy delta shifting cost model

When right zones survive reuse, their source offsets must be shifted by
`delta = newSource.length − doc.source.length`.  Eagerly traversing every node
in every right zone would cost O(total_nodes_in_right_zones) — potentially
O(n).  The implementation defers this work.

**`deferShiftZone`** (incremental.ts:635–649):

1. `pendingShiftDeltas.get(zone)` — WeakMap lookup → O(1).
2. Creates a new `Zone` object with shifted `startOffset`/`endOffset` but the
   **same `nodes` array** reference → O(1).
3. `pendingShiftDeltas.set(newZone, totalDelta)` → O(1).
4. Copies signature cache entry if present → O(1).

```text
T_deferShift_per_zone = O(1)
T_deferShift_total    = O(Z_right) = O(Z − z_dirty)
```

**`materializeZone`** (incremental.ts:653–664):

Triggered lazily when a consumer first accesses `doc.zones` (line 682).
Calls `shiftNode` on every node in the zone.  `shiftNode` uses an iterative
explicit stack, visiting every node in the subtree once:

```text
T_materialize_per_zone = O(nodes_in_zone)
T_materialize_total    = O(total_nodes) = O(n)
```

Crucially, materialization happens **on first consumer access**, not during the
edit.  If the consumer never reads `doc.zones` (e.g., only reads `doc.source`),
materialization cost is **0**.

If the consumer reads after _k_ successive edits, the accumulated deltas are
composed: each `deferShiftZone` adds its delta to the existing pending delta
(line 635–649).  Materialization still traverses each node exactly once,
applying the composed delta in a single pass:

```text
T_materialize_after_k_edits = O(n)      (same as after 1 edit)
```

### Closed-form bound

Combining all pipeline stages:

```text
T_edit(n, Δ, Z, H)
    ≤ T_validate(Δ)  + T_fingerprint(H)  + T_dirtyFind(Z)
    + T_reparse(n)   + T_probe(n)         + T_shift(Z)
    + T_assemble(Z)  + T_clone(H)

    ≤ O(Δ) + O(H) + O(Z) + O(n) + O(n) + O(Z) + O(Z) + O(H)

    = O(n + Δ + Z + H)
```

Since Δ ≤ n (inserted text cannot exceed new source length) and Z ≤ n
(each zone spans ≥ 1 character) and H is independent of n:

```text
T_edit(n) ≤ O(n)     (worst case, dominated by reparse budget or full-rebuild fallback)
```

For the **typical case** where the edit is localized (small Δ, small dirty
window, most zones reused):

```text
T_edit_typical ≤ O(W_dirty + Z_right + H)
```

where W_dirty is the dirty window width (proportional to edit locality, **not**
to n) and Z_right is the number of right zones getting lazy-shifted (O(1)
each).  In an editor scenario with single-character keystrokes, W_dirty is
typically a few hundred characters and Z_right is the number of zones after the
cursor — each costing O(1) via deferred shifting.

### Zone count vs. incremental overhead trade-off (1.2.4+)

The closed-form bound makes the Z dependency explicit: `findDirtyRange`,
`deferShiftZone`, and `assemble` all cost **O(Z)**.  When the edit is highly
localised (W_dirty ≪ n), Z becomes the dominant term.  More zones ≠ faster.

**Zone splitting changes the source of Z.**  Before 1.2.4, Z was entirely
determined by the distribution of `raw` / `block` nodes ("hard zone breakers")
in the document.  1.2.4 introduces `softZoneNodeCap` (default 64,
`zones.ts:30`): non-breaker nodes are flushed into a new zone every time the
accumulator reaches the cap.  The resulting zone count is approximately:

```text
Z ≈ N_breaker + ⌈N_nonbreaker / softNodeCap⌉
```

where `N_breaker` is the raw/block node count and `N_nonbreaker` is the
text/inline/escape/separator node count.  For a given document, smaller
`softNodeCap` → more zones → narrower dirty windows (W_dirty ↓) but higher
scaffold cost (Z ↑).

**Empirical data (1 MB document, Kunpeng 920 aarch64, Node v24.14.0,
head-of-document single-character replacement):**

| Zone count | Source | Incremental median | Full parse | Speedup | Notes |
|------------|--------|--------------------|------------|---------|-------|
| 264 | Pure inline, softCap=64 | ~12 ms | ~127 ms | **~10×** | Sweet spot |
| 1 571 | Sparse raw (every 50 lines) | ~12 ms | ~130 ms | **~10×** | Sweet spot |
| 3 757 | Moderate raw (every 20 lines) | ~15 ms | ~130 ms | ~9× | Still good |
| 7 015 | Dense raw (every 10 lines) | ~19 ms | ~130 ms | ~7× | Scaffold rising |
| 17 871 | Ultra-dense raw (every 3 lines) | ~38 ms | ~136 ms | ~3.5× | Z dominates |

> Head-of-document edits are worst-case direction (Z_right ≈ Z); tail edits are
> faster.

**Sweet spot: a few hundred to a few thousand zones.**  In this range the dirty
window is narrow enough while scaffold overhead remains negligible, yielding
~10× speedup.  Above ~10 000 zones, the scaffold cost (primarily the linear
scan in `findDirtyRange` and per-zone object creation in `deferShiftZone`)
consumes most of the savings.

This is why `SOFT_ZONE_NODE_CAP` defaults to 64 rather than a smaller value —
it keeps Z in the hundreds-to-thousands range for typical documents, landing
squarely in the sweet spot.

### Low-zone guard (1.2.4+)

When `prevZones.length ≤ 1` (incremental.ts:942), the incremental path has no
reusable zone boundaries — the dirty window is the entire document.  In this
case the `findDirtyRange` + `seam probe` + `assemble` overhead is pure waste.

1.2.4 adds a guard at the entry of `updateIncrementalInternal`: if
`prevZones.length ≤ 1`, it immediately calls `fullRebuild()`, skipping the
entire incremental pipeline.  This guarantees that single-zone documents (pure
text, pure inline, no handlers, etc.) are **never slower** than a bare full
parse.

### Session adaptive strategy complexity

`createIncrementalSession` (incremental.ts:1063–1247) wraps
`tryUpdateIncrementalInternal` with an adaptive strategy layer.

**`applyEdit`** (incremental.ts:1180–1240):

| Step | Cost | Code location |
|------|------|---------------|
| Strategy check (`strategy === "full-only"`) | O(1) | line 1185 |
| Edit ratio computation | O(1) | lines 1190–1192 |
| Ratio gate (`editRatio > maxEditRatioForIncremental`) | O(1) | line 1194 |
| Cooldown gate (`preferFullMode && cooldownRemaining > 0`) | O(1) | lines 1200–1204 |
| `tryUpdateIncrementalInternal` call | T_edit | line 1212 |
| Timing: `now()` before + after | O(1) | lines 1210, 1215 |
| `recordBounded(incrementalDurations, …)` | O(1) | line 1216 |
| `recordBounded(fallbackMarks, …)` | O(1) | line 1221 |
| `maybeAdaptPolicy()` | see below | line 1222 |

**`maybeAdaptPolicy`** (incremental.ts:1148–1175):

- Early exit if `strategy !== "auto"` → O(1).
- `average(fallbackMarks)` iterates at most `sampleWindowSize` elements →
  O(sampleWindowSize).
- `average(incrementalDurations)` and `average(fullDurations)` → same bound.
- `sampleWindowSize` is bounded by session options (default **24**,
  incremental.ts:1084); the `recordBounded` helper at line 1112 enforces
  `bucket.length ≤ sampleWindowSize` by shifting excess entries.

```text
T_adaptPolicy = O(sampleWindowSize) = O(24) = O(1)
```

Therefore the total session overhead per edit is O(1) — constant, independent
of n:

```text
T_session_edit = T_edit + O(1) = same asymptotic class as raw updateIncremental
```

### Comparison with full parse

| Operation | Worst case | Typical (local edit) | Notes |
|-----------|-----------|---------------------|-------|
| `parseIncremental` (initial) | Θ(n) | Θ(n) | Equivalent to `parseStructural` + `buildZones` |
| `updateIncremental` (edit) | O(n) | O(W_dirty) | Worst case degrades to full rebuild |
| `session.applyEdit` | O(n) | O(W_dirty) | Plus O(1) strategy overhead |
| Materializing `doc.zones` | O(n) | O(n) | Lazy delta applied in single pass |

In the common editor scenario (keystroke-level edits, W_dirty ≪ n):

```text
Full parse per keystroke:    Θ(n) × k keystrokes = Θ(k·n)
Incremental per keystroke:   O(W_dirty) × k       = O(k·W_dirty)     (+ one O(n) materialization)
```

The incremental path wins whenever `k · W_dirty + n < k · n`, which holds for
any `W_dirty < n` and `k ≥ 2`.

### Worst-case input models

Three orthogonal axes produce worst-case behaviour specific to the incremental
path.

#### 1. Maximum dirty window expansion: every zone boundary is just unstable

**Construction.**  A document where every zone's last node is a partial tag that
can absorb content from the next zone.  Each expansion step adds one zone, and
the right-boundary stability check (incremental.ts:793) fails every time.

**Analysis.**  Expansion proceeds until either:
- The boundary stabilises (loop terminates), or
- `cumulativeReparsedBytes > cumulativeBudget = max(2n, 1024)` (line 774).

Window widths form an increasing sequence W_1 < W_2 < … < W_k.  Even without
overlap, Σ W_i ≤ 2n before the budget fires.  The subsequent `fullRebuild()` is
O(n).  Total cost:

```text
T_worst_expand = O(2n) + O(n) = O(n)
```

The quadratic Σ_{i=1}^{k} W_i term is **not** quadratic because the budget
prevents the sum from exceeding 2n.

#### 2. Maximum seam probe cost: giant zones make probe window approach n

**Construction.**  A document with Z = 3 zones of roughly equal width n/3 each.
An edit touches zone 1; zones 2–3 are right candidates.  The probe window spans
min(3, 2) = 2 zones of width ≈ 2n/3.

> **1.2.4 note:** The low-zone guard (incremental.ts:942) diverts
> `prevZones.length ≤ 1` to full rebuild before the probe is reached.
> Therefore the degenerate case of a _single_ giant zone never hits the seam
> probe in practice.  However, Z = 2–3 still reaches the probe with large
> windows.

**Analysis.**  Probe reparse: O(2n/3) = O(n).  Signature comparison: bounded by
`RIGHT_REUSE_PROBE_SIGNATURE_NODE_BUDGET = 4096` nodes (line 332), each costing
O(1) via `fnvFeedStringBounded` (hash.ts:36–49, bounded to 64 characters).
Signature cost = O(4096) = O(1).

```text
T_worst_probe = O(n) + O(1) = O(n)
```

Combined with reparse budget: the total across dirty-window reparse + probe is
at most O(n) + O(n) = O(n).  If both hit their worst case simultaneously, the
full-rebuild fallback caps the total at O(n).

#### 3. Maximum fingerprint mismatch: every edit brings new options

**Construction.**  The caller passes a different `parseOptions` object on every
`applyEdit` call, causing the fingerprint check (incremental.ts:910–935) to
detect a mismatch every time.

**Analysis.**  Mismatch triggers `fullRebuild()` immediately — before any dirty
range computation, reparse, or probe.  Each full rebuild is O(n).

```text
T_worst_fingerprint = O(n) per edit
```

This is the expected fallback behaviour, not a bug.  The fingerprint check is
O(H) — one hash computation — which is negligible compared to the O(n) rebuild
it triggers.  The session's `maybeAdaptPolicy` will detect the repeated
fallbacks and switch strategy to `"full-only"` after `minSamplesForAdaptation`
(default 6) samples, eliminating the fingerprint overhead entirely.
