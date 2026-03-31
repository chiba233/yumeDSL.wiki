# 源码位置追踪

[Token 遍历](zh-CN-Token-遍历) | [错误处理](zh-CN-错误处理)

你的 DSL 源码是一整串文本，解析后变成了 token 树——但如果用户写错了，你怎么告诉他"第 3 行第 12 列有问题"？
这就是位置追踪干的事：**给每个 token 打上它在源码里的精确坐标**。

---

## 整体流程

```
                         源码文本
                            │
                   trackPositions: true
                            │
                  ┌─────────┴──────────┐
                  ▼                     ▼
           buildPositionTracker    解析器扫描
          （扫一遍文本，建行偏移表）  （正常解析流程）
                  │                     │
                  ▼                     ▼
           PositionTracker         token 产出时
             .resolve(offset)      查表 → 填 position
           （在行表里二分查找）
                                        │
                                        ▼
                              TextToken.position = {
                                start: { offset, line, column },
                                end:   { offset, line, column }
                              }
```

**关掉时（默认）：** 不建表、不算坐标、几乎零开销。
**打开时：** 建表扫一遍文本，之后每次查坐标走一次二分查找，都很快。

---

## 怎么开

传 `trackPositions: true` 给 parseRichText 或 parseStructural 就行。两者都支持：

- `parseRichText` → 在 `TextToken.position` 上拿到坐标
- `parseStructural` → 在 `StructuralNode.position` 上拿到坐标

```ts
const tokens = parseRichText("hello $$bold(world)$$", {
    handlers: {bold: {inline: (t, _ctx) => ({type: "bold", value: t})}},
    trackPositions: true,
});

// tokens[0].position → { start: {offset:0, line:1, column:1}, end: {offset:6, line:1, column:7} }
// tokens[1].position → { start: {offset:6, line:1, column:7}, end: {offset:21, line:1, column:22} }
```

---

## 坐标长什么样

### SourcePosition

```ts
interface SourcePosition {
    offset: number;   // 0 起始，UTF-16 code unit 偏移
    line: number;      // 1 起始，行号
    column: number;    // 1 起始，列号
}
```

### SourceSpan

```ts
interface SourceSpan {
    start: SourcePosition;
    end: SourcePosition;
}
```

每个 token 的 `position` 就是一个 `SourceSpan`——标记它在源码里从哪开始、到哪结束。

---

## buildPositionTracker(text)

```ts
function buildPositionTracker(text: string): PositionTracker
```

位置追踪的核心引擎。它做的事情不复杂：

1. **扫描一遍文本**，记下每个换行符后面的偏移量（也就是每行第一个字符的位置），存成一张行偏移表
2. **返回一个 PositionTracker**，它有一个 `resolve(offset)` 方法
3. 你给 `resolve` 一个偏移量，它在行偏移表里做一次二分查找，告诉你这个偏移量在第几行第几列

```ts
interface PositionTracker {
    resolve(offset: number): SourcePosition;
}
```

> **重要：** 建一次就够了，别对每个切片都重新建。下面讲子串解析时会用到这一点。

---

## 解析子字符串：baseOffset 和 tracker

实际场景中你经常需要**只解析大文档的一部分**——比如从 Markdown 里抠出一段 DSL 来解析。
这时坐标就麻烦了：解析器看到的是切片，但你希望报错坐标指向原始文档。

```
原始文档:  "first line\nprefix $$bold(world)$$ suffix"
                                ↑ offset 18
切片:      "$$bold(world)$$"
                ↑ 切片内部 offset 0，但在原文里是 18
```

### 两种模式对比

```
模式 A：只传 baseOffset               模式 B：传 baseOffset + tracker（推荐）
┌──────────────────────┐              ┌──────────────────────┐
│ offset ✅ 正确偏移     │              │ offset ✅ 正确偏移     │
│ line   ❌ 切片内的行号  │              │ line   ✅ 原文行号     │
│ column ❌ 切片内的列号  │              │ column ✅ 原文列号     │
└──────────────────────┘              └──────────────────────┘
```

### 推荐做法

```ts
const fullText = "first line\nprefix $$bold(world)$$ suffix";
const tracker = buildPositionTracker(fullText);  // 建一次！
const start = 18;
const slice = fullText.slice(start, 33);

const tokens = parseRichText(slice, {
    handlers: {bold: {inline: (t, _ctx) => ({type: "bold", value: t})}},
    trackPositions: true,
    baseOffset: start,   // 告诉解析器切片的起点
    tracker,             // 用原文的行表来算 line/column
});

// tokens[0].position.start.offset → 18  （原文中的绝对位置）
// tokens[0].position.start.line   → 2   （原文第 2 行）
// tokens[0].position.start.column → 8   （原文第 8 列）
```

---

## parseRichText vs parseStructural 的位置差异

两者的位置语义不同：**parseRichText 反映规范化后的渲染范围，parseStructural 反映原始源码范围。**

这意味着同一段源码，两个 API 给出的 `position.end` 不一样。以 `$$info()*\nhello\n*end$$\nnext`（27 字符）为例：

```
                          parseRichText 的 end
                          ↓
$$info()*\nhello\n*end$$\n next
                        ↑
                        parseStructural 的 end
```

| API             | info 的 end.offset | 原因              |
|-----------------|-------------------|-----------------|
| parseRichText   | 23（吃掉尾部 `\n`）     | block 规范化时消耗了换行 |
| parseStructural | 22（停在 `$$` 处）     | 原始语法位置，不做规范化    |

**Block 子节点也一样：** parseRichText 会为前导换行做偏移调整，parseStructural 给你原始位置。

---

## 性能

关掉追踪就没有任何额外开销。打开之后，对大多数应用场景影响也很小。

| 状态                          | 开销                          |
|-----------------------------|-----------------------------|
| `trackPositions: false`（默认） | 不分配行表、不产出 position 对象、几乎零开销 |
| `trackPositions: true`      | 行表扫一遍文本建好，之后每次查坐标走二分查找      |

下面是库内基准测试的大致量级（~48 KB 输入），供参考：

| API             | 不开追踪    | 开追踪     | 额外开销       |
|-----------------|---------|---------|------------|
| parseRichText   | ~360 ms | ~360 ms | 差异在测量噪音范围内 |
| parseStructural | ~7.1 ms | ~7.6 ms | 约 7%       |

在常见文本规模下，额外开销通常可以忽略。parseStructural 的 7% 来自结构化节点更多、每个都要算坐标；parseRichText 由于 token
数量相对少，开销基本测不出来。
