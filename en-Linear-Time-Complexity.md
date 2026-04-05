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
| `parseRichText`   | Θ(n)       | `parseStructural` Θ(n) + render/materialize Θ(n) = Θ(n)             |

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
| `walkTokens`      | Recursive (`walk` calls itself for nested token values) | No                           |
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
