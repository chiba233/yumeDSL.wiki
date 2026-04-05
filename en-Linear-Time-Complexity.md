# Linear-Time Complexity

[Home](Home) | [Performance](en-Performance) | [Source Position Tracking](en-Source-Position-Tracking)

This page explains why both `parseStructural` and `parseRichText` run in **Θ(n)** time, what _n_
means, and what controls the hidden constant factor in practice.

---

## Core claim

Since `1.1.2`, both parser entry points have a worst-case **Θ(n)** time complexity:

| API               | Worst-case | Reason                                                              |
|-------------------|------------|---------------------------------------------------------------------|
| `parseStructural` | Θ(n)       | Single scan pointer `i` in a `while` main loop; no per-level rescan |
| `parseRichText`   | Θ(n)       | `parseStructural` Θ(n) + render/materialize Θ(n) = Θ(n)            |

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
  `findRawClose`, and skips inner inline spans via `findInlineClose`. Each source character is
  covered by at most one such skip call, keeping the total work across all skip calls within a
  single `findBlockClose` invocation at O(n).

---

## Formal upper bound

The intuition "every character is scanned once" needs a tighter statement. Here is the proof sketch,
derived directly from the source.

### Invariant: each source position is visited by exactly one frame

The structural parser (`parseNodesWithFactory`) maintains an explicit `stack: ParseFrame[]`.
Each iteration of the main `while (stack.length > 0)` loop does exactly one of:

1. **Frame completion** — `frame.i >= frame.textEnd`: pops the frame (no character consumed).
2. **Character consumption** — all other branches: advances `frame.i` by ≥1.

Inline child frames start at `info.argStart` and share the parent's `textEnd`; when the child
completes, `completeChild` sets `parent.i = closeStart + endTag.length`, jumping past the child's
consumed range. Raw / block child frames operate on `[contentStart, closeStart)`, a non-overlapping
subrange. Therefore, across all frames, **each source character position is processed by exactly
one frame**.

### Bounding total iterations

- Character-consumption iterations ≤ n (each position visited once).
- Frame-completion iterations = number of pops = number of pushes.
  Each push requires at least `|tagPrefix| + 1 + |tagOpen|` characters (default `$$x(` = 4 chars),
  so pushes ≤ n / 4.
- **Total main-loop iterations ≤ n + n/4 ≤ 2n.**

### Bounding per-iteration work

Each iteration executes a fixed cascade of `startsWith` checks (detailed in the
[branch budget section](#per-character-branch-budget-k) below). With default syntax, the worst case
is _k_ ≈ 15 `startsWith` calls per iteration, each O(1) because all syntax tokens have fixed
length (1–3 chars).

In addition, root/block-level tags pay a one-time `findTagArgClose` forward scan to determine form.
The characters covered by this scan overlap with the subsequent child frame's parse range, so each
character may be visited at most **twice** on this path (once by form detection, once by parsing).

### Closed-form bound

Combining the three components:

```
T_structural(n) ≤ (2n) · k + n
                = (2k + 1) · n
                ≤ C₁ · n

where k ≤ 15 (per-iteration branch budget, default syntax)
      → C₁ ≤ 31
```

For the render layer (`renderNodes`), each `IndexedStructuralNode` is visited exactly once, and
`materializeTextTokens` visits each `TextToken` at most once (WeakSet skip). Since both
nodes ≤ n and tokens ≤ n:

```
T_render(n) ≤ C₂ · n
```

Therefore:

```
T_parseRichText(n) = T_structural(n) + T_render(n) ≤ (C₁ + C₂) · n = C · n
```

This is the formal **T(n) ≤ C · n** that closes the proof.

---

## Worst-case input model

The constant _C_ is not uniform — different input shapes stress different branches. Here are the
three worst-case axes and the concrete inputs that maximize them.

### 1. Maximum branch density: escape-prefix spam

```
\z\z\z\z\z\z\z\z\z\z...
```

Every `\` triggers the escape-prefix hit path. `readEscapedSequence` matches the escape char, then
checks all 9 `escapableTokens` in length-descending order (default syntax: `)$$`, `)%`, `)*`,
`%%`, `**`, `(`, `)`, `|`, `\`). Since `z` doesn't start any of them, all 9 miss. The `\` is
then treated as a plain character (not an escape). This is the input that maximizes
per-character branch count: **k ≈ 12–15** per position.

A valid escape like `\(\(\(\(...` matches `(` after 6 misses (the first 5 tokens plus `%%`/`**`
don't start with `(`), so the per-`\` cost is lower but still significant.

In both cases there is no rescan — the pointer still advances by at least 1 per iteration, so
total work is still ≤ 15n.

### 2. Maximum stack depth: pure inline nesting

```
$$a($$a($$a($$a($$a($$a(x)$$)$$)$$)$$)$$)$$
```

Each `$$a(` pushes one frame onto the explicit stack. With default syntax, minimum tag overhead is
4 chars (`$$` + 1 name char + `(`), so maximum stack depth ≤ n/4. Since `1.1.2`, the parser uses
an explicit array stack — not the call stack — so this is bounded only by heap memory. **No stack
overflow at any depth.**

The 50-million-layer stress test in the [Performance](en-Performance) page proves this empirically.

### 3. Maximum form-detection overhead: root-level inline tags

```
$$a(x)$$$$a(x)$$$$a(x)$$$$a(x)$$...
```

Every tag sits at root level, so each one triggers `getTagCloserType` → `findTagArgClose`. The
form-detection scan covers the same characters that the child frame will re-parse, giving a 2×
factor on those characters. But since each character is covered by at most one form-detection call
and one parse pass, the total is still ≤ 2n.

### Combined worst case

No single input can maximize all three axes simultaneously (dense tags leave no room for escape
spam; deep nesting reduces root-level form-detection calls). The realized worst case is always a
trade-off among them, and the total stays within C · n.

---

## Per-character branch budget (_k_)

The main loop at each character position `i` executes a fixed cascade of checks. Here is the
exact sequence, counted from source (structural.ts line 484+):

| Step | Check | Calls | When |
|------|-------|-------|------|
| 1 | Frame end: `frame.i >= frame.textEnd` | 1 cmp | Always |
| 2 | Escape: `readEscapedSequence` → `startsWith(escapeChar)` | 1 | Always |
| 2b | Escapable scan (only if escape char matches) | ≤ E | E = `escapableTokens.length` (default 9) |
| 3 | Inline argClose: `startsWith(tagClose)` | 1 | Inline frame only |
| 3b | Suffix: `startsWith(endTag)`, `startsWith(rawOpen)`, `startsWith(blockOpen)` | ≤ 3 | tagClose hit + parenDepth = 0 |
| 4 | Unexpected endTag: `startsWith(endTag)` | 1 | Non-inline frame only |
| 5 | Separator: `startsWith(tagDivider)` | 1 | `insideArgs` only |
| 6 | Tag head: `readTagStartInfo` → `startsWith(tagPrefix)` + char class checks | 1+ | Always (if no earlier match) |
| 7 | Paren tracking: `startsWith(tagOpen)` | 1 | Inline frame, no tag match |

**Totals by input class** (default syntax, E = 9):

| Input class | Typical _k_ | Path taken |
|-------------|-------------|------------|
| Plain text (no syntax chars) | **3–4** | escape miss → endTag miss → tagPrefix miss → appendBuf |
| Normal rich text | **4–6** | occasional tag hits add gating + form checks |
| Dense inline | **5–8** | frequent tagClose / tagPrefix checks per char |
| Escape-prefix heavy | **12–15** | escape char hit → all E tokens scanned → fall through |

So `T(n) = O(k · n)` with **k ≈ 3–15** depending on input shape. For the dominant real-world
case (normal rich text), k ≈ 4–6.

---

## Definition of _n_

```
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

## Empirical constants (v1.1.7)

All times are from the [Performance](en-Performance) page, same environment (Kunpeng 920 / Node v24.14.0).

### Full-document parse (~200 KB, n = 204,803)

| API               | Time     | Per code unit |
|-------------------|----------|---------------|
| `parseRichText`   | ~30.6 ms | ~149 ns       |
| `parseStructural` | ~23.3 ms | ~114 ns       |

### With position tracking (~200 KB, n = 204,840)

| API               | Time      | Per code unit |
|-------------------|-----------|---------------|
| `parseRichText`   | ~34.07 ms | ~166 ns       |
| `parseStructural` | ~18.49 ms | ~90 ns        |

### Lightweight utilities (~200 KB, n = 200,067)

| Operation         | Time     | Per unit                                         |
|-------------------|----------|--------------------------------------------------|
| `printStructural` | ~3.3 ms  | ~16.5 ns/char — Θ(total node text size)          |
| `buildZones`      | ~0.62 ms | Θ(top-level nodes); 1,837 zones from 6,121 nodes |
| `walkTokens`      | ~0.38 ms | Θ(total tokens); 10,711 visits                   |

`buildZones` iterates only the top-level `StructuralNode[]` array (zones.ts), so its cost scales
with the number of top-level nodes, not with source length directly. The per-char figure
(~3.1 ns/char) is a derived number from this specific benchmark and should not be extrapolated to
inputs with different node-to-character ratios.

These constants are machine-specific and benchmark-specific; they are not comparable across groups.

### Stack safety notes for utility functions

The two parser entry points (`parseStructural`, `parseRichText`) and `materializeTextTokens` are
fully stack-iterative (explicit stack + `while` loop). However, several utility functions still use
**native recursion**:

| Function          | Recursion style                                         | Stack-safe?                  |
|-------------------|---------------------------------------------------------|------------------------------|
| `printStructural` | Recursive (`printNodes` calls itself for children)      | No — deep trees can overflow |
| `walkTokens`      | Iterative (explicit stack + `while` loop)               | Yes                          |
| `mapTokens`       | Recursive (`map` calls itself for nested token values)  | No                           |

For typical document depths (hundreds of levels) this is not a concern. It only matters for
pathological inputs in the tens-of-thousands range — the same inputs where the parser itself was
converted to iterative in `1.1.2`.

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

```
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
