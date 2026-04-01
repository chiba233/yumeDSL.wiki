# 增量结构解析

[源码位置追踪](zh-CN-源码位置追踪) | [API 参考](zh-CN-API-参考)

## 概述

`createIncrementalStructural` 是一个一次性解析配置的工厂函数，返回两个纯函数：

- **`parse(source)`** — 全量结构解析，等价于 `parseStructural` 加 `trackPositions: true`
- **`update(doc, edit, newSource)`** — 在编辑后更新已解析的文档

两者都返回 `IncrementalDocument`，其 `.tree` 是标准的 `StructuralNode[]`——和 `parseStructural` 输出完全同类型。下游所有 API（`nodeAtOffset`、`parseSlice`、`lintStructural` 等）无需改动。

---

## 为什么要单独的工厂？

`createIncrementalStructural` 包装一个 `Parser`，加了两件事：输出上附带 zone 元数据，以及一个 `update` 函数——它的签名是为将来的增量优化设计的。当前 `update` 委托全量重解析——`doc` 和 `edit` 是预留参数，等解析器级 safe-offset 追踪落地后才会真正使用。

这个工厂的意义是现在就锁定 API 形态，让消费者先接入，优化到来时零改动：

```ts
import { createParser, createIncrementalStructural } from "yume-dsl-rich-text";

const parser = createParser({ handlers: { /* ... */ } });
const inc = createIncrementalStructural(parser);

// 首次解析 — 结果等价于 parseStructural(source, { trackPositions: true })
let doc = inc.parse(source);

// 用户编辑了 offset 100..105 → "hello"
doc = inc.update(doc, {
    startOffset: 100,
    oldEndOffset: 105,
    newText: "hello",
}, newSource);

doc.tree;   // StructuralNode[] — 配合 nodeAtOffset、parseSlice 等使用
doc.zones;  // Zone[] — 内部用，当作不透明数据
doc.source; // string — 这个快照对应的源文本
```

---

## API

### `createIncrementalStructural(source)`

```ts
const createIncrementalStructural: (
    source: StructuralSource,
) => IncrementalStructural;
```

从任何有 `structural` 方法的对象创建增量解析器——通常是 `createParser(...)` 返回的 `Parser`。无需重复配置：增量解析器委托给 source 的 `structural` 方法。

#### `StructuralSource`

```ts
interface StructuralSource {
    structural(text: string, options?: StructuralParseOptions): StructuralNode[];
}
```

`createParser(...)` 满足此接口。

### `parse(source)`

```ts
(source: string) => IncrementalDocument
```

带位置追踪的全量结构解析。等价于 `parseStructural(source, { handlers, trackPositions: true })`，但返回附带 zone 元数据的 `IncrementalDocument`。

### `update(doc, edit, newSource)`

```ts
(doc: IncrementalDocument, edit: Edit, newSource: string) => IncrementalDocument
```

在编辑后更新已解析的文档。调用者必须提供新的源文本——解析器不会自己应用编辑（和 tree-sitter 同一惯例）。

### `Edit`

```ts
interface Edit {
    startOffset: number;    // 旧源文本中的起始偏移（包含）
    oldEndOffset: number;   // 旧源文本中的结束偏移（不包含）
    newText: string;        // 替换文本（空字符串表示删除）
}
```

### `IncrementalDocument`

```ts
interface IncrementalDocument {
    readonly source: string;
    readonly tree: readonly StructuralNode[];
    readonly zones: readonly Zone[];
}
```

- `tree` — 和 `parseStructural` 输出完全同类型
- `zones` — 内部 zone 元数据，当作不透明数据
- `source` — 这个快照对应的源文本

---

## 完整管线示例

```ts
import {
    createIncrementalStructural,
    createSimpleInlineHandlers,
    createSimpleRawHandlers,
    buildPositionTracker,
    createParser,
} from "yume-dsl-rich-text";
import { parseSlice, nodeAtOffset } from "yume-dsl-token-walker";

// ── 工厂（一次性）──
const parser = createParser({
    handlers: {
        ...createSimpleInlineHandlers(["bold", "italic"]),
        ...createSimpleRawHandlers(["code"]),
    },
});

const inc = createIncrementalStructural(parser);

// ── 首次解析 ──
let fullText = loadDocument();
let doc = inc.parse(fullText);

// ── 用户编辑 ──
const editOffset = 500;
fullText = applyEdit(fullText, editOffset, "旧词", "新词");

doc = inc.update(doc, {
    startOffset: editOffset,
    oldEndOffset: editOffset + 2,
    newText: "新词",
}, fullText);

// ── 下游：定位 + 切片 ──
const tracker = buildPositionTracker(fullText);
const hit = nodeAtOffset(doc.tree, editOffset);
if (hit?.position) {
    const tokens = parseSlice(fullText, hit.position, parser, tracker);
    // tokens 的 offset/line/column 指向原文
}
```

---

## 性能参考

基于 ~200 KB（210K 字符，2562 token，1281 真实标签节点）实测。
测试环境：HiSilicon TaiShan-v110（鲲鹏 920）24 核 aarch64 / 32 GB / Node v24.14.0。

| 步骤 | 耗时 | 说明 |
|------|------|------|
| 全量 `parseRichText` | ~1382 ms | 完整 handler 管线 |
| 全量 `parseStructural` + 追踪 | ~40.9 ms | 比 parseRichText 快 ~35 倍 |
| `nodeAtOffset`（定位） | ~0.14 ms | 遍历结构树 |
| `parseSlice`（36 字符节点） | ~0.025 ms | 只解析改动区域 |

增量管线（`parseStructural` + `nodeAtOffset` + `parseSlice`）对比全量 `parseRichText` 快约 **8000 倍**。完整基准分析详见[源码位置追踪 — 增量解析实战](zh-CN-源码位置追踪#增量解析实战parseslice-到底有多快)。

---

## 当前状态与路线图

### 当前（`update` 委托全量重解析）

`update` 当前内部委托 `parse`——始终产出正确结果，但尚未跳过未变化区域。

**原因：** 结构解析器存在无限前向耦合。`findBlockClose` 向前扫描穿过嵌套的 raw/block/inline 标签以找到 `*end$$`。一个退化标签的 closer 扫描可以跨越任意远的距离，穿越看似独立的 zone 边界。这意味着旧文档的 zone 边界对新文档没有安全保证。

### 下一步：解析器级安全偏移追踪

正确的增量优化需要解析器在扫描过程中输出**经验证的 depth-0 偏移**——扫描器可证明处于顶层、没有未闭合标签的位置。只有这些才是可信的分割点。

实现草案：
1. 在 `parseNodes` 中，每完成一个顶层节点（text flush、标签关闭、或退化），将当前偏移记录到 `safeOffsets: number[]`
2. `IncrementalDocument` 在 zones 之外存储这些安全偏移
3. `update` 找到编辑前最近的安全偏移，验证其之前的源码未变，从那里开始重解析

这是解析器内部工作，不影响公共 API。当它落地时，`update` 会自动变快，无需消费者改代码。

### API 现在已稳定

`IncrementalStructural` 接口、`IncrementalDocument`、`Edit`、`Zone` 类型已定型。现在就可以接入——优化会是同一接口背后的透明加速。
