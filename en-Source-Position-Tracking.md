# Source Position Tracking
[Token Traversal](en-Token-Traversal) | [Error Handling](en-Error-Handling)

Single-pass position tracking with zero extra cost when disabled.

## Enabling

Pass `trackPositions: true` to parseRichText or parseStructural.

```ts
const tokens = parseRichText("hello $$bold(world)$$", {
    handlers: {bold: {inline: (t, _ctx) => ({type: "bold", value: t})}},
    trackPositions: true,
});
// tokens[0].position -> { start: {offset:0, line:1, column:1}, end: {offset:6, line:1, column:7} }
// tokens[1].position -> { start: {offset:6, line:1, column:7}, end: {offset:21, line:1, column:22} }
```

## Types

### SourcePosition
```ts
interface SourcePosition {
    offset: number;   // 0-indexed UTF-16 code unit offset
    line: number;      // 1-indexed
    column: number;    // 1-indexed
}
```

### SourceSpan
```ts
interface SourceSpan {
    start: SourcePosition;
    end: SourcePosition;
}
```

## buildPositionTracker(text)

```ts
function buildPositionTracker(text: string): PositionTracker
```

Build a reusable line-offset table from text. Internally:
1. Scans text once, recording offset of every `\n` + 1 as a line start
2. Returns a PositionTracker with resolve(offset) method
3. resolve() uses O(log n) binary search on the line-start table

### PositionTracker interface
```ts
interface PositionTracker {
    resolve(offset: number): SourcePosition;
}
```

Build once, reuse across all slice parses. Do NOT call buildPositionTracker per slice.

## Parsing Substrings: baseOffset and tracker

When parsing a substring from a larger document:

```ts
const fullText = "first line\nprefix $$bold(world)$$ suffix";
const tracker = buildPositionTracker(fullText);
const start = 18;
const slice = fullText.slice(start, 33);

const tokens = parseRichText(slice, {
    handlers: {bold: {inline: (t) => ({type: "bold", value: t})}},
    trackPositions: true,
    baseOffset: start,
    tracker,
});
// tokens[0].position.start.offset -> 18 (absolute)
// tokens[0].position.start.line -> 2 (correct in fullText)
// tokens[0].position.start.column -> 8 (correct in fullText)
```

### Without tracker (only baseOffset)
offset shifted correctly. line/column are LOCAL to substring.

### With tracker (recommended)
All three fields correct against original document.

## Position Coverage: parseRichText vs parseStructural

Example with `$$info()*\nhello\n*end$$\nnext` (27 chars):

| API | info token position.end.offset | Covers |
|-----|-------------------------------|--------|
| parseRichText | 23 (past trailing \n) | `$$info()*\nhello\n*end$$\n` |
| parseStructural | 22 (stops at $$) | `$$info()*\nhello\n*end$$` |

parseRichText consumes trailing \n as part of block normalization.

### Block children offset
- parseRichText: adjusted for leading line-break normalization
- parseStructural: raw syntax positions, no normalization

## Performance

When trackPositions is false (default):
- No line-offset table allocated
- No position objects produced
- Negligible overhead (a few null checks)

When enabled: line table built once O(n), each resolution O(log n).

Baseline throughput (~48 KB input):

| API | Time/call |
|-----|-----------|
| parseRichText | ~360 ms |
| stripRichText | ~358 ms |
| parseStructural | ~7.1 ms |

trackPositions overhead:

| API | Without | With | Overhead |
|-----|---------|------|----------|
| parseRichText | 360 ms | 359 ms | ~0% |
| parseStructural | 7.1 ms | 7.6 ms | ~7% |
