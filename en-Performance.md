# Performance

[Home](Home) | [API Reference](en-API-Reference) | [Source Position Tracking](en-Source-Position-Tracking)

This page collects the parser performance notes that used to be scattered across multiple wiki pages.

---

## Daily Document Benchmark

Measured on Kunpeng 920 aarch64 / Node v24.14.0.

### Full-document parse (~200 KB)

This round was re-measured version-by-version, process-by-process: `1.1.0` / `1.1.1` / `1.1.2` /
`1.1.3` / `1.1.4` / `1.1.5` / `1.1.6`/ `1.1.7` each ran in its own Node process, so heap and JIT
state from one version did not pollute the next. Test input was `204,803` bytes.

| API               |      1.1.0 |    1.1.1 |    1.1.2 |    1.1.3 |    1.1.4 |    1.1.5 |    1.1.6 |    1.1.7 |
|-------------------|-----------:|---------:|---------:|---------:|---------:|---------:|---------:|---------:|
| `parseRichText`   | ~4514.2 ms | ~40.5 ms | ~37.4 ms | ~38.1 ms | ~34.0 ms | ~42.3 ms | ~29.9 ms | ~30.6 ms |
| `parseStructural` |   ~36.1 ms | ~35.0 ms | ~33.4 ms | ~29.7 ms | ~26.2 ms | ~34.7 ms | ~29.0 ms | ~23.3 ms |

This is the headline benchmark for normal blog / CMS / editor documents.

Three immediate reads:

- `1.1.0` has an obviously abnormal `parseRichText` path and should no longer be used as the
  performance reference for the current line
- within `1.1.1` to `1.1.5`, the fastest `parseRichText` build is `1.1.3`
- `parseStructural` keeps tightening across the line; in the current data both `1.1.6` and
  `1.1.7` are now in the ~20 ms class, and the added `1.1.7` re-run measured `~20 ms`

### `onError` version differences (`1.1.x`)

This section is about compatibility, not speed. The summary below compares the same fixture set
across `parseRichText`, `stripRichText`, and `parseStructural`, looking only at the error-code
sequence delivered to the `onError` callback.

| Behavior group | Versions                  |
|----------------|---------------------------|
| A              | `1.1.0`, `1.1.5`          |
| B              | `1.1.1`                   |
| C              | `1.1.2`, `1.1.3`, `1.1.4` |

So `onError` semantics inside `1.1.x` did not evolve monotonically. There were at least two
behavior drifts. From this point on, compatibility checks use `1.1.2` / `1.1.3` / `1.1.4` as the
`onError` baseline.

The practical differences can be summarized in three lines:

- `1.1.0` and `1.1.5` form one group: on `parseRichText` / `stripRichText` they more readily report
  block-degrade paths as `INLINE_NOT_CLOSED`, while on `parseStructural` they also miss a set of
  unclosed-tag / recovery-path errors
- `1.1.1` is its own group: compared with `1.1.2` to `1.1.4`, it does not report
  `BLOCK_CLOSE_MALFORMED` for the "[Block/Unknown] text mixed with unknown block" class
- `1.1.2` / `1.1.3` / `1.1.4` match each other exactly and are now the compatibility baseline

### Version memory profile (`parseStructural`)

Below is the structural-memory comparison across the recent parser rewrites.

First, the exact same-machine measurements we currently have for normal documents:

Measured on Kunpeng 920 aarch64 / Node v24.14.0.

| Case                                        | 1.1.4       | 1.1.5       | 1.1.6       | 1.1.7       |
|---------------------------------------------|-------------|-------------|-------------|-------------|
| 200 KB dense inline, `heapUsed` after parse | `52.77 MB`  | `46.32 MB`  | `40.89 MB`  | `41.03 MB`  |
| 2 MB dense inline, `heapUsed` after parse   | `216.65 MB` | `146.08 MB` | `137.76 MB` | `128.73 MB` |
| 20k nested inline, `heapUsed` after parse   | `19.95 MB`  | `65.20 MB`  | `66.81 MB`  | `66.37 MB`  |

`sampledPeakRss` from the same run:

| Case                | 1.1.4       | 1.1.5       | 1.1.6       | 1.1.7       |
|---------------------|-------------|-------------|-------------|-------------|
| 200 KB dense inline | `116.45 MB` | `119.53 MB` | `112.76 MB` | `113.57 MB` |
| 2 MB dense inline   | `350.50 MB` | `289.46 MB` | `294.95 MB` | `281.85 MB` |
| 20k nested inline   | `348.50 MB` | `288.70 MB` | `291.84 MB` | `281.76 MB` |

Second, the version-to-version memory shape:

| Version | Public `parseStructural` memory shape                                                                                                                                                                                                                                                                            | Practical read                                                                                                                                                                                                            |
|---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `1.1.1` | Highest overhead among the post-two-phase releases. Public structural parsing still built the indexed tree first, then converted to a public tree through a separate strip phase                                                                                                                                 | Much better throughput than `1.1.0`, but not yet optimized for public-tree memory peak                                                                                                                                    |
| `1.1.2` | Same public-tree allocation shape as `1.1.1`, but stack-safe and fully iterative                                                                                                                                                                                                                                 | Deep nesting stopped overflowing the call stack, but public structural memory peak was still a separate problem                                                                                                           |
| `1.1.3` | Lower than `1.1.1` / `1.1.2` after `stripMeta` stopped building a whole-tree `Map<IndexedStructuralNode, StructuralNode>`                                                                                                                                                                                        | Large public-tree runs improved enough to make 20 M / 30 M / 40 M / 50 M structural parses complete with expanded heaps                                                                                                   |
| `1.1.4` | Same structural memory class as `1.1.3`                                                                                                                                                                                                                                                                          | `1.1.4` focused on shared base-resolution and timing improvements, not another structural-memory-layout change                                                                                                            |
| `1.1.5` | First release in this line to remove the public API's "second tree": after scanning, the public path no longer duplicates the indexed tree into a public tree                                                                                                                                                    | This is where the main public-structural memory tier drops; 10 M-scale parse time and RSS also improve materially                                                                                                         |
| `1.1.6` | Same single-public-tree architecture as `1.1.5`, but with a tighter scan-phase allocation strategy: text buffering now accumulates by ranges/segments instead of repeated string concatenation, and raw / block child frames keep sharing source ranges instead of eagerly slicing substrings                    | Large runs stay in the `1.1.5` memory class, while day-to-day document `heapUsed` / RSS drop further; the reason is not another tree-layout rewrite, but fewer temporary strings and intermediate objects during scanning |
| `1.1.7` | Same architecture as `1.1.6`; optimizations focus on the render layer and scan-phase constants: render-layer `trimBlockBoundaryTokens` no longer deep-clones the entire children array; `flushBuffer` uses direct string concatenation for the common 1–2 segment-pair case, avoiding temporary array allocation | 2 MB dense inline `heapUsed` drops from `1.1.6`'s ~138 MB to ~129 MB; other cases stay in the same class                                                                                                                  |

The short read is: `1.1.5` removes the large public-structural memory step, `1.1.6` keeps that layout while pushing
scan-phase constants down, and `1.1.7` continues squeezing margins in the render layer and small paths.

### Position tracking overhead

Measured on ~200 KB input (`204,840` bytes), 20 samples per case.

| API               | Without tracking | With tracking | Overhead |
|-------------------|------------------|---------------|----------|
| `parseRichText`   | ~22.45 ms        | ~34.07 ms     | ~51.8%   |
| `parseStructural` | ~14.88 ms        | ~18.49 ms     | ~24.3%   |

This run says three practical things:

- `trackPositions` is still well within normal editor-budget territory, but it is not free
- the visible overhead is much higher on `parseRichText` than on `parseStructural`
- if a pipeline needs tighter budgeting, `parseRichText + trackPositions` is the first place to inspect

### Substring parse: `baseOffset` / `tracker`

This run uses a fixed 53-character slice, matching the substring scenario from
[Source Position Tracking](en-Source-Position-Tracking). 800 samples per case.

| API                     | `baseOffset` | `tracker` | Read                   |
|-------------------------|--------------|-----------|------------------------|
| `parseRichText` slice   | ~23.78 µs    | ~20.62 µs | same performance class |
| `parseStructural` slice | ~14.26 µs    | ~13.47 µs | same performance class |

The measured read is straightforward:

- both `baseOffset` and `tracker` stay in the tens-of-microseconds range
- `tracker` does not turn substring parsing into a millisecond-scale path
- `parseStructural` remains lighter than `parseRichText` on substring work

---

## Incremental Parsing

Scenario: same ~200 KB document, editing one 36-character tag in the middle.
Sampling:

- full parses: 20 samples
- `nodeAtOffset` / `parseSlice`: 1600 samples
- `buildPositionTracker`: 400 samples

| Step                                                | Time           | Notes                                        |
|-----------------------------------------------------|----------------|----------------------------------------------|
| Full `parseRichText`                                | ~19.45 ms      | Re-parse the full 200 KB                     |
| Full `parseStructural` + tracking                   | ~18.85 ms      | Rebuild structural tree plus positions       |
| `nodeAtOffset` locate                               | ~456.76 µs     | Find the affected node on the old tree       |
| `parseSlice` incremental parse                      | ~8.36 µs       | Parse only the 36-character hit slice        |
| `buildPositionTracker` rebuild                      | ~997.18 µs     | Needed only when newline layout changes      |
| **Incremental total (`nodeAtOffset + parseSlice`)** | **~465.12 µs** | Local reparse without rebuilding the tracker |

This makes the boundary very clear:

- full parse remains a tens-of-milliseconds operation
- `nodeAtOffset + parseSlice` stays sub-millisecond
- the only clearly visible extra step is `buildPositionTracker`, and even that matters only when
  newline layout changes

---

## Pathological Deep-Nesting Stress

Input shape: a single-chain inline nest, `$$bold($$bold(...x...)$$)$$`.
Each table row below uses the same shape with the listed layer count (5,000 / 20,000 / 200,000 / 1,000,000 /
10,000,000 / 20,000,000 / 30,000,000 / 40,000,000 / 50,000,000).

Measured on Kunpeng 920 aarch64 / Node v24.14.0. `depthLimit` set to each layer count + 100 (no degradation).
Large-scale high-layer runs in this section use an expanded heap budget; exact memory notes and
run conditions are listed below the table.

| API                         | 1.1.0          | 1.1.1     | 1.1.2-1.1.4                                 | 1.1.5                                  | 1.1.6                                  |
|-----------------------------|----------------|-----------|---------------------------------------------|----------------------------------------|----------------------------------------|
| `parseStructural(5000)`     | Stack overflow | ~7119 ms  | **~19 ms**                                  | **~33.73 ms**                          | **~36.30 ms**                          |
| `parseRichText(5000)`       | ~9731 ms       | ~17216 ms | **~23 ms**                                  | **~41.12 ms**                          | **~34.58 ms**                          |
| `parseStructural(20000)`    | —              | —         | **~61 ms**                                  | **~44.79 ms**                          | **~37.89 ms**                          |
| `parseRichText(20000)`      | —              | —         | **~61 ms**                                  | **~134.35 ms**                         | **~53.58 ms**                          |
| `parseStructural(200000)`   | —              | —         | **~667 ms**                                 | **~361.20 ms**                         | **~421.45 ms**                         |
| `parseRichText(200000)`     | —              | —         | **~844 ms**                                 | **~1096.81 ms**                        | **~1209.64 ms**                        |
| `parseStructural(1000000)`  | —              | —         | **~2.8 s**                                  | **~2.39 s**                            | **~2.50 s**                            |
| `parseRichText(1000000)`    | —              | —         | **~6.4 s**                                  | **~6.20 s**                            | **~6.00 s**                            |
| `parseStructural(10000000)` | —              | —         | **~28.6 s**                                 | **~17.3 s** (separately re-measured)   | **~18.7 s** (separately re-measured)   |
| `parseRichText(10000000)`   | —              | —         | **~50 s**                                   | Same class, not re-measured separately | Same class, not re-measured separately |
| `parseStructural(20000000)` | —              | —         | **~89.9 s** (`--max-old-space-size=12288`)  | Same class, not re-measured separately | Same class, not re-measured separately |
| `parseStructural(30000000)` | —              | —         | **~163.1 s** (`--max-old-space-size=18432`) | Same class, not re-measured separately | Same class, not re-measured separately |
| `parseStructural(40000000)` | —              | —         | **~210.0 s** (`--max-old-space-size=24576`) | Same class, not re-measured separately | Same class, not re-measured separately |
| `parseStructural(50000000)` | —              | —         | **~224.1 s** (`--max-old-space-size=32768`) | Same class, not re-measured separately | Same class, not re-measured separately |

Note: `1.1.5` / `1.1.6` have been separately re-measured through `1000000`, and
`parseStructural(10000000)` has also been measured separately. Only the `20000000+` rows remain in
the same fully iterative `1.1.2+` class without page-specific reruns.

Note: the public `parseStructural(20000000)` path now completes after `stripMeta` was rewritten to
build the public tree directly without the intermediate `Map<IndexedStructuralNode, StructuralNode>`.
The 20 M / 30 M / 40 M / 50 M runs above used `NODE_OPTIONS=--max-old-space-size=12288 / 18432 / 24576 / 32768`
respectively, and finished at roughly:

- Estimated reference for the 10 M row: roughly `--max-old-space-size=8192` is a reasonable
  budget for this scale as well. This value was not recorded as a separate benchmark setting, so
  treat it as an engineering estimate rather than a logged measurement.
- 20 M: 10.7 GB heap / 11.9 GB RSS
- 30 M: 16.1 GB heap / 17.0 GB RSS
- 40 M: 21.4 GB heap / 22.7 GB RSS
- 50 M: 26.8 GB heap / 28.0 GB RSS

Under Node's default heap limit, high-layer public-tree runs may still OOM depending on machine
limits.

Stack overflow thresholds per version (same environment, binary search, ±50 layers):

| API               | 1.1.0        | 1.1.1        | 1.1.2+                     |
|-------------------|--------------|--------------|----------------------------|
| `parseStructural` | ~3172 layers | ~1611 layers | No limit (fully iterative) |
| `parseRichText`   | ~3269 layers | ~3221 layers | No limit (fully iterative) |

1.1.2 eliminated three independent deep-nesting bottlenecks:

1. **Stack overflow** — `parseNodes`, `renderNodes`, `stripMeta`, `extractText`, and
   `materializeTextTokens` converted from recursion to explicit stack iteration. Nesting
   depth is now bounded only by heap memory
2. **`materializeTextTokens` O(n²) re-traversal** (render layer) — each handler invocation
   recursed into the full subtree. A `materializedArrays` WeakSet now marks processed
   subtrees so subsequent calls skip them — O(n)
3. **`findInlineClose` / `findTagArgClose` O(n²) forward scan** (structural layer) — each
   inline nesting level scanned forward for the matching close. Now uses lazy close: inline
   child frames continue scanning on the parent's text and complete when they encounter
   `)$$`; gating-confirmed inline-only tags skip `getTagCloserType` entirely — O(n)

5000-layer `parseRichText`: 1.1.1 ~17 s → 1.1.2 **~23 ms** (~740x faster).

From `1.1.2` onward, this version line has effectively crossed a generation boundary on stack
safety:

- `1.1.0` / `1.1.1` still had to worry about call-stack limits
- `1.1.2+` mostly turns the problem into a heap-budget question instead

So this section should be read as a long-term note about stack safety and worst-case-path
complexity, not as a day-to-day patch-by-patch benchmark that needs constant refreshing.

---

## Lightweight Utility Ops

Measured on ~200 KB document (200,067 chars, 6,121 structural nodes, 5,509 rendered tokens).

| Operation             | Time     | Notes                           |
|-----------------------|----------|---------------------------------|
| `printStructural`     | ~3.3 ms  | Lossless round-trip             |
| `buildZones`          | ~0.62 ms | 1,837 zones                     |
| `walkTokens`          | ~0.38 ms | 10,711 visits                   |
| `mapTokens` identity  | ~1.0 ms  | Wrapper-only cost               |
| `mapTokens` transform | ~1.2 ms  | Rename every `bold` to `strong` |

These utility operations are effectively free compared with the parser itself in editor pipelines.
