# 源码位置追踪
[Token 遍历](zh-CN-Token-遍历) | [错误处理](zh-CN-错误处理)

单次扫描的位置追踪，禁用时零额外开销。

## 启用方式

向 parseRichText 或 parseStructural 传入 `trackPositions: true`。

```ts
const tokens = parseRichText("hello $$bold(world)$$", {
    handlers: {bold: {inline: (t, _ctx) => ({type: "bold", value: t})}},
    trackPositions: true,
});
// tokens[0].position -> { start: {offset:0, line:1, column:1}, end: {offset:6, line:1, column:7} }
// tokens[1].position -> { start: {offset:6, line:1, column:7}, end: {offset:21, line:1, column:22} }
```

## 类型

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

从文本构建可复用的行偏移表。内部过程：
1. 扫描文本一次，记录每个 `\n` + 1 的偏移量作为行起始位置
2. 返回一个带有 resolve(offset) 方法的 PositionTracker
3. resolve() 使用 O(log n) 二分查找行起始表

### PositionTracker 接口
```ts
interface PositionTracker {
    resolve(offset: number): SourcePosition;
}
```

构建一次，跨所有切片解析复用。不要对每个切片调用 buildPositionTracker。

## 解析子字符串：baseOffset 和 tracker

当从较大文档中解析子字符串时：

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

### 不使用 tracker（仅 baseOffset）
offset 正确偏移。line/column 是子字符串的本地值。

### 使用 tracker（推荐）
三个字段都相对于原始文档正确。

## 位置覆盖范围：parseRichText 与 parseStructural

以 `$$info()*\nhello\n*end$$\nnext`（27 个字符）为例：

| API | info token 的 position.end.offset | 覆盖范围 |
|-----|-------------------------------|--------|
| parseRichText | 23（越过尾部 \n） | `$$info()*\nhello\n*end$$\n` |
| parseStructural | 22（停在 $$ 处） | `$$info()*\nhello\n*end$$` |

parseRichText 将尾部 \n 作为 block 规范化的一部分消耗。

### Block 子节点偏移
- parseRichText：已针对前导换行规范化进行调整
- parseStructural：原始语法位置，无规范化

## 性能

当 trackPositions 为 false（默认）时：
- 不分配行偏移表
- 不生成位置对象
- 开销可忽略不计（几个 null 检查）

启用时：行表构建一次 O(n)，每次解析 O(log n)。

基准吞吐量（~48 KB 输入）：

| API | 每次调用时间 |
|-----|-----------|
| parseRichText | ~360 ms |
| stripRichText | ~358 ms |
| parseStructural | ~7.1 ms |

trackPositions 开销：

| API | 不启用 | 启用 | 开销 |
|-----|---------|------|----------|
| parseRichText | 360 ms | 359 ms | ~0% |
| parseStructural | 7.1 ms | 7.6 ms | ~7% |
