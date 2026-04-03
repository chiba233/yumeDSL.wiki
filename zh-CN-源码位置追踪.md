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
    handlers: {bold: {inline: (t, ctx) => ({type: "bold", value: t})}},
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
    handlers: {bold: {inline: (t, ctx) => ({type: "bold", value: t})}},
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

### 追踪开销

下面是实测基准（~200 KB 输入，2562 个 token，含 1281 个真实标签节点）。
测试环境：HiSilicon TaiShan-v110（鲲鹏 920）24 核 aarch64 / 32 GB / Node v24.14.0。
每项跑 3 轮 × 每轮 5 次（含 warmup），取三轮均值。

| API             | 不开追踪   | 开追踪    | 额外开销       |
|-----------------|--------|--------|------------|
| parseRichText   | ~33 ms | ~34 ms | 差异在测量噪音范围内 |
| parseStructural | ~29 ms | ~30 ms | 差异在测量噪音范围内 |

两个 API 的追踪开销都几乎测不出来。parseRichText 1.1.1 内部改用结构化解析驱动，性能已与 parseStructural
处于同一量级，追踪带来的额外分配成本被解析本身淹没。

### 病理压力场景：5000 层深嵌套

上面的 200 KB 基准代表的是“真实大文档”场景。另一类完全不同的压力输入，是单链式深嵌套：

```txt
$$bold($$bold($$bold(... x ...)$$)$$)$$
```

在 Node v24.14.0 上，`depthLimit` 显式提高到 6000 后，同机实测：

| API                     | 1.1.0     | 1.1.1（当前） | 说明                    |
|-------------------------|-----------|-----------|-----------------------|
| `parseStructural(5000)` | 栈溢出       | ~7119 ms  | 1.1.1 至少恢复到“能跑完”      |
| `parseRichText(5000)`   | ~10125 ms | ~17216 ms | 1.1.1 仍不是这个病理输入上的最快版本 |

这不是 1.1.1 的主基准胜场。1.1.1 的核心优化目标是“正常文档体量下，避免旧版在闭合查找上的重复扫描”。5000 层单链嵌套主要拿来测
**栈安全** 和 **最坏路径**，不代表日常博客 / CMS / 编辑器输入分布。

---

## 增量解析实战：parseSlice 到底有多快

上面的基准说明了"追踪本身不贵"，但真正能救命的是：**配合 `parseSlice`（来自 `yume-dsl-token-walker`
），你可以只重新解析改动的那一小块，而不是整篇文档。**

### 场景

同一份 ~200 KB 文档（210K 字符，2562 个 token），用户在文档中间某个 `$$bold(...)$$` 标签里改了一个词（36 字符的节点）。你需要拿到更新后的
token 树。

### 三种策略对比

```
策略 A：全量 parseRichText
┌──────────────────────────────────────────────┐
│  把 200 KB 全部重新走一遍 parseRichText        │
│  ≈ 33 ms                                      │
└──────────────────────────────────────────────┘

策略 B：全量 parseStructural（每次重建）
┌──────────────────────────────────────────────┐
│  和 A 速度接近，但产出结构树可供增量查找         │
│  ≈ 40.9 ms                                    │
└──────────────────────────────────────────────┘

策略 C：parseStructural（缓存）+ parseSlice（增量）  ← 推荐
┌──────────────────────────────────────────────┐
│  首次：parseStructural 建树 ≈ 41.6 ms         │
│  之后每次编辑：                                 │
│    1. nodeAtOffset 定位改动节点   ≈ 0.143 ms   │
│    2. parseSlice 只解析那个节点   ≈ 0.025 ms   │
│                                               │
│  增量更新总耗时 ≈ 0.17 ms                      │
└──────────────────────────────────────────────┘
```

### 实测数据

| 步骤                        | 耗时           | 说明                 |
|---------------------------|--------------|--------------------|
| 全量 `parseRichText`        | ~33 ms       | 200 KB 完整解析        |
| 全量 `parseStructural` + 追踪 | ~30 ms       | 只识别标签边界，不走 handler |
| `nodeAtOffset` 定位         | ~0.143 ms    | 遍历结构树，定位命中节点       |
| `parseSlice` 增量解析         | ~0.025 ms    | 只解析 36 字符的小切片      |
| `buildPositionTracker` 重建 | ~1.056 ms    | 全文行偏移表扫描（仅换行变动时需要） |
| **增量总计（定位 + 切片）**         | **~0.17 ms** | **只重解析命中的局部区域**    |

### 为什么还有差距

parseRichText 1.1.1 虽然已经很快（200 KB ≈ 33 ms），但它仍要扫描整篇文档。
parseSlice 只切出改动节点覆盖的那一小段（这里只有 36 个字符），在这个小切片上跑 parseRichText——其余 200 KB 完全不碰。

parseSlice 的耗时和**切片大小**成正比，和**文档大小**无关。一个 36 字符的标签，无论在 10 KB 还是 200 KB
的文档里，解析时间都是 ~0.025 ms。对于单节点编辑场景，关键收益是把重解析工作限制在局部，而不是每次都重新扫描整篇文档。

### 代码：全量 vs 增量

```ts
import {createParser, createSimpleInlineHandlers, buildPositionTracker} from "yume-dsl-rich-text";
import {parseSlice, nodeAtOffset} from "yume-dsl-token-walker";

const parser = createParser({
    handlers: createSimpleInlineHandlers(["bold", "italic", "color"]),
});

// ── 200 KB 文档 ──
let fullText = buildLargeDocument(); // ~200 KB 的 DSL 文本

// ═══════════════════════════════════════════
// 策略 A：全量——每次编辑都重新解析整篇
// ═══════════════════════════════════════════
const tokensA = parser.parse(fullText);
// ≈ 33 ms，每次编辑都要付这个代价

// ═══════════════════════════════════════════
// 策略 C：增量——首次建树，之后只解析改动区域
// ═══════════════════════════════════════════

// 第一步：建结构树（只做一次）
let tree = parser.structural(fullText, {trackPositions: true});
// ≈ 29 ms

// 第二步：建 tracker（只做一次）
let tracker = buildPositionTracker(fullText);

// ── 用户编辑了 offset 105407 附近的内容 ──
const editOffset = 105407;
fullText = applyEdit(fullText, editOffset, "旧词", "新词");

// 第三步：定位改动落在哪个节点（≈ 0.14 ms）
const hitNode = nodeAtOffset(tree, editOffset);

// 第四步：只解析那个节点（≈ 0.025 ms）
if (hitNode?.position) {
    const freshTokens = parseSlice(fullText, hitNode.position, parser, tracker);
    // freshTokens 的 position 指向原文的正确行列
}
```

### 关键要点

1. **tracker 只建一次。** `buildPositionTracker` 扫一遍全文建行偏移表（200 KB ≈ 1 ms）。如果文档换行结构没变（只改了行内内容），旧
   tracker 仍然有效。如果插入/删除了换行，需要重建——但 1 ms 的重建成本也远低于全量解析。

2. **结构树的价值在于增量定位。** `parseStructural` 和 `parseRichText` 速度已经接近（200 KB：~29 ms vs ~33 ms），但
   parseStructural 产出的结构树支持 `nodeAtOffset` 定位，这是增量解析的前提。全量解析时选哪个都行，增量场景必须用
   parseStructural。

3. **parseSlice 的耗时和切片大小成正比，和文档大小无关。** 36 字符的标签无论在 10 KB 还是 200 KB 的文档里，解析时间都一样。

4. **位置坐标自动映射回原文。** 传了 tracker 之后，parseSlice 返回的 token 的 `position.line` / `position.column`
   直接指向原始全文的行列，不需要手动换算。

### 什么时候该用、什么时候不该用

| 场景                     | 建议                                                |
|------------------------|---------------------------------------------------|
| 一次性解析（SSG、构建时）         | 直接 `parseRichText`，没必要分两步                         |
| 文档 < 200 KB            | 直接 `parseRichText`，200 KB 也只要 ~33 ms              |
| 超大文档 > 500 KB 或按键级实时编辑 | `parseStructural` + `parseSlice`，增量解析避免每次按键都全量扫描  |
| 批量 lint 几百个文件          | `parseStructural` + `lintStructural`，只需结构信息不必完整解析 |
