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

```text
text: string
options: ParseOptions   ← handlers / blockTags / allowForms / syntax / tagName /
                          createId / onError / position
       │
       ▼
parseRichText(text, options)               (parse.ts:163)
       │
       ├── if (!text) return [];           ← empty-string short-circuit, none of the stages below run
       │
       ├── base = resolveParsePipelineBase(text, options)         (parse.ts:135)
       │       │
       │       ├── gating = buildGatingContext(handlers, allowForms)   (resolveOptions.ts)
       │       │       └── splits handlers into inline / raw / block buckets, computes
       │       │           registeredTags and allowInline — the indices the gating layer needs
       │       │
       │       ├── blockTagSet = resolveBlockTags(gating.handlers, options.blockTags)   (parse.ts:79)
       │       │       └── deriveBlockTags first auto-derives a lookup from
       │       │           handler.raw / handler.block; if options.blockTags overrides any tag,
       │       │           the user declaration replaces the derived entry only for those tags
       │       │
       │       └── resolved = resolveBaseOptions(text, options)        (resolveOptions.ts)
       │               └── resolves the final syntax / tagName / tracker (a PositionTracker
       │                   is constructed when options.position is enabled, otherwise null)
       │
       ├── seed = 0; createId = options.createId ?? (() => `rt-${seed++}`)
       │
       ├── renderCtx = createRenderContextFromBase(text, base, createId)   (parse.ts:144)
       │       └── packs source / handlers / registeredTags / allowInline /
       │           blockTagSet / tracker / syntax / createId into a RenderContext.
       │           Note: only the tracker is shared with structural — not its final span semantics.
       │
       └── return withLegacyAmbientState(syntax, tagName, createId, () =>
                renderNodes(
                    parseStructuralWithResolved(text, base.resolved, base.gating, options.onError),
                    renderCtx,
                    "root",
                ),
           )
              │
              │   ▲ withLegacyAmbientState is the compatibility shim (parse.ts:101):
              │     it temporarily injects ambient state via withSyntax /
              │     withTagNameConfig / withCreateId so legacy utilities that don't
              │     accept ctx still work. suppressDeprecation keeps the shim itself
              │     from emitting warnings.
              ▼
parseStructuralWithResolved(text, resolved, gating, onError)         (structural.ts)
       │
       └── parseNodesWithFactory(text, factory, depth=0, insideArgs=false,
                                 baseOffset=0, syntax, tagName, gating,
                                 tracker, onError)
              │
              ├── Closure-local syntax tokens: endTag / escapeChar / tagPrefix / tagOpen /
              │   tagClose / tagDivider / rawOpen / rawClose / blockOpen / blockClose
              │   are pulled out of syntax once and only read inside the main loop.
              │
              ├── Internal helpers:
              │     · pushNode / appendBuf / flushBuffer (structural.ts:284)
              │       — flushBuffer uses a segment-pair fast path for 1- or 2-segment buffers,
              │         avoiding any temporary array allocation
              │     · pushChildFrame / completeChild (structural.ts:340)
              │     · tryPushInlineChild (structural.ts:453)
              │       — gating check + flushBuffer + makeFrame + push, all in one
              │     · buildComplexMeta (structural.ts:408) — meta and span for raw / block
              │
              ├── stack: ParseFrame[] = [makeFrame(text, 0, false, 0)]
              │     — this is the explicit stack that replaced recursion in 1.1.2
              │
              └── while (stack.length > 0) {                          (structural.ts:484)
                      const frame = stack[stack.length - 1];

                      ── Branch A: frame done (488)
                         if (frame.i >= frame.textEnd) {
                             if (frame.closingEndTag !== null) {
                                 // inline frame ran off the end without closing:
                                 //   emitError("INLINE_NOT_CLOSED")
                                 //   pop, return the tag header to the parent buf as plain text
                             } else {
                                 flushBuffer(frame); pop();
                                 if (returnKind === null) return frame.nodes;  // root exit
                                 completeChild(frame);                          // hand result to parent
                             }
                             continue;
                         }

                      ── Branch B: escape sequence (518)
                         readEscapedSequence(frameText, i, syntax)
                             ↓ on an escape-char hit, checks escapableTokens in length-descending order
                         on match: flushBuffer → pushNode(factory.escape(...)) → i = next

                      ── Branch C: inline frame's argClose detection (535)
                         Entered only when frame.closingEndTag !== null:
                             if (startsWith(tagClose, i)) {
                                 if (parenDepth > 0) {        // bare inner (
                                     parenDepth--; appendBuf; i += tagClose.length
                                 } else if (startsWith(endTag, i)) {     // )$$
                                     flushBuffer; pop; completeChild     // inline close
                                 } else if (startsWith(rawOpen, i)) {    // )%
                                     call findRawClose, run gating check, then
                                     push raw child frame OR fall back to text
                                 } else if (startsWith(blockOpen, i)) {  // )*
                                     call findBlockClose, push blockArgs child frame
                                     (two phases: args first, then content frame)
                                 } else {
                                     // a lone ) — neither close nor a known suffix → plain char
                                     appendBuf; i++
                                 }
                             }
                         (after Branch C runs, the loop `continue`s — D / E / F are skipped)

                      ── Branch D: unexpected endTag in a non-inline frame
                         else if (startsWith(endTag, i)) {
                             // endTag found where it shouldn't be: emitError and skip past
                         }

                      ── Branch E: separator inside args
                         else if (frame.insideArgs && startsWith(tagDivider, i)) {
                             flushBuffer; pushNode(factory.separator(...)); i++
                         }

                      ── Branch F: tag header
                         info = readTagStartInfo(frameText, i, syntax, tagName)
                             ↓ internally: startsWith(tagPrefix) + char-class check on the name
                         if info != null:
                             closer = getTagCloserType(frameText, info, syntax, blockTagSet)
                                 ↑ this is the **only** place that calls findTagArgClose,
                                   to decide form (inline / raw / block) at root/block level
                             dispatch on closer:
                                 inline → tryPushInlineChild
                                 raw    → buildComplexMeta + push raw child frame directly
                                 block  → buildComplexMeta + push blockArgs child frame
                             if gating rejects: degrade to text, appendBuf the entire tag header

                      ── Branch G: bare ( counter inside an inline frame
                         else if (frame.closingEndTag !== null && startsWith(tagOpen, i)) {
                             parenDepth++; appendBuf; i++
                         }

                      ── Branch H: fallback text
                         else { appendBuf; i++; }
                  }
       │
       │   parseNodesWithFactory returns StructuralNode[]
       │   (the factory tags each node as IndexedStructuralNode for the render layer)
       ▼
Helper scans (only triggered at root/block level — never per inline-nesting level):
   · findTagArgClose   (scanner.ts) — used by getTagCloserType, runs once per new tag header
   · findBlockClose    (scanner.ts) — block-form close boundary search, manages its own depth
   · findRawClose      (scanner.ts) — raw-form close boundary search
   · findInlineClose   (scanner.ts) — legacy path; the inline-frame main loop never enters it

       │
       ▼
renderNodes(structuralNodes, renderCtx, "root")             (render.ts)
       │
       ├── Explicit-stack walk over each IndexedStructuralNode:
       │     · text     node → mergeTextToken (merges with the previous adjacent text token)
       │     · escape   node → readEscaped → emit createTextToken
       │     · separator     → only meaningful inside an args context
       │     · inline   node → look up handlers[tag], call handler({ args, ctx, ... })
       │                      handler may call materializeTextTokens(children, ctx)
       │     · raw      node → handler.raw({ raw, ctx, ... })
       │     · block    node → handler.block({ args, body, ctx, ... })
       │                      surrounded by normalizeBlockTagContent /
       │                      consumeBlockTagTrailingLineBreak for line-break handling
       │
       ├── Tokens returned by handlers go through appendToken:
       │     · type === "text" → mergeTextToken (merge with adjacent text)
       │     · everything else → push directly
       │
       └── materializeTextTokens(children, ctx)         (builders.ts)
              └── On entry, checks the WeakSet `materializedArrays`
                  (builders.ts:83–86): if the child array has already been materialized,
                  return immediately and skip walking the subtree again.
                  This is the change that killed the render-layer O(n²) in 1.1.2.
       │
       ▼
TextToken[] — this is the final return value of parseRichText
```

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