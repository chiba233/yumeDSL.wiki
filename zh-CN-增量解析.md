# 增量解析

[性能](zh-CN-性能) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

`parseStructural(...)` 已经很快，但在编辑器工作流里，你通常不希望每次按键都做一次全量 structural 扫描。
本页介绍 `yume-dsl-rich-text` 新增的“增量 structural 缓存”API。

增量 API 会维护：

- `tree`：强制开启 `trackPositions: true` 的 `StructuralNode[]`
- `zones`：由 `buildZones(tree)` 得到的 `Zone[]`

它不是 tree-sitter 那种节点复用；核心策略是“重解析脏区 + 复用未触及的 zone”。

## 什么时候用

- 文档较大（几十 KB 以上），并且你在编辑器里按键级别反复跑 structural parse。
- 你需要维护一个稳定的 `StructuralNode[]` + `Zone[]` 缓存，驱动高亮、outline、lint、增量管线等。
- 你希望把 structural 缓存与 `yume-dsl-token-walker` 的 `parseSlice(...)` 组合，实现“只重解析被编辑区域”的
  `TextToken[]` 生成。

如果你已经能定位到需要重解析的区域，并且只需要 substring parse，那么单用 `parseSlice(...)` 往往就够了。

## 心智模型

这个缓存是“基于 zone 的切片复用”，不是“基于节点的结构共享”：

- `Zone` 可以理解为源码里的一段连续区间 + 覆盖该区间的顶层 `StructuralNode[]`。
- `buildZones(...)` 会把顶层结构节点切成一组连续 zones。
- breaker 规则：`raw` / `block` 每个节点单独成 zone。
- 合并规则：相邻的 `text` / `escape` / `separator` / `inline` 会合并到同一个 zone。
- 增量更新只重解析一个脏区切片，然后把结果和左右未命中的 zones 拼起来：
  - 左侧 zones：直接引用复用
  - 脏区 zones：重建
  - 右侧 zones：按 delta 递归深拷贝并平移 `position`

公共语义目标是正确性：在边界假设成立时，`updateIncremental(...)` 的结果应与全量
`parseStructural(newSource, { trackPositions: true })` 一致。

## `updateIncremental(...)` 的工作流程

`updateIncremental(...)` 逻辑可以拆成四个阶段：

1. 校验 edit/newSource 一致性。edit offsets 必须对旧文本 `doc.source` 合法，`newSource.length` 必须符合长度 delta，
   `edit.newText` 必须等于 `newSource.slice(startOffset, startOffset + newText.length)`。
2. 根据 zone overlap 选择初始脏区。它会找与 `[edit.startOffset, edit.oldEndOffset)` 相交的 zone，并加一格左缓冲 + 一格右缓冲。
   若完全无 overlap，则当成“插入在 zone 缝隙”处理，dirty 相邻 zones。
3. 右边界稳定化（只向右扩）。用 `newSource` 建 tracker，并解析 `newSource.slice(dirtyStartNew, dirtyEndNew)`，同时用
   `baseOffset=dirtyStartNew` 把 `position` 回指到整篇 `newSource`。若右边界仍不稳定，则向右多吃一个 zone 重试，直到稳定或 EOF。
4. 拼接 zones。左侧复用、脏区重建、右侧深拷贝平移位置再复用。

### 脏区选择的常见例子

常见编辑场景大致是：

- 在 zone 内替换：有 overlap，dirty 会覆盖该 zone，并带左右各一格缓冲。
- 在 zone 边界插入：无 overlap，dirty 会选择插入点附近相邻的 zones。
- 在 offset 0 插入：insertionIndex 变成 0，dirty 会包含 zone 0，确保新前缀能被解析进第一段 zone。

## 边界与回退

这个算法需要一些明确假设；当假设不成立时，全量重建一般更可靠也更便宜。

### 左边界

左边界扩张固定为“一格 zone 缓冲”。如果你的 edit 可能影响到更靠左的解析状态，建议直接全量：

```ts
doc = parseIncremental(newSource, doc.parseOptions);
```

### 多段编辑（批处理）

增量接口按“一次调用对应一个 edit”设计。遇到 IME、格式化、协作合并等情况时，可以按编辑器应用顺序把 edit 拆开连续调用。

如果调用方只持有最终 `newSource` 和一组 patch，可以在编辑器层把 patch 合并成一次大的 edit，再调用一次 `updateIncremental(...)`。

### zone 尾部覆盖缺口

正常 parse 输出的 zones 应覆盖整段源码且无空隙。为防御“快照被调用方手动篡改”等异常情况，
当 `edit.startOffset` 或 `edit.oldEndOffset` 落在 `doc.zones` 最后一个 zone 的 `endOffset` 右侧时，
`updateIncremental(...)` 会回退到 `parseIncremental(...)` 全量重建。

## 导出

```ts
import {
  parseIncremental,
  updateIncremental,
} from "yume-dsl-rich-text";

import type {
  IncrementalDocument,
  IncrementalEdit,
  IncrementalParseOptions,
} from "yume-dsl-rich-text";
```

### `parseIncremental(source, options?)`

```ts
function parseIncremental(
  source: string,
  options?: IncrementalParseOptions,
): IncrementalDocument;
```

构建一个新的增量快照：

- structural parse 强制开启 `trackPositions: true`（内部强制）。
- 调用 `buildZones(tree)` 生成 `zones`。
- 记录 `parseOptions`，默认供后续 `updateIncremental(...)` 复用。

### `updateIncremental(doc, edit, newSource, options?)`

```ts
function updateIncremental(
  doc: IncrementalDocument,
  edit: IncrementalEdit,
  newSource: string,
  options?: IncrementalParseOptions,
): IncrementalDocument;
```

对已有快照应用一次编辑：

- `edit.startOffset` / `edit.oldEndOffset` 的坐标基于旧文本 `doc.source`。
- `newSource` 是编辑后的完整文本（编辑器已持有；此 API 不重复应用 edit）。
- 内部会保守地选择脏区（覆盖到的 zone + 左右各一格邻居）并重解析。
- 如果重解析导致右边界不稳定，会向右扩展脏区，直到边界稳定或到达 EOF。
- 左边界扩展目前是固定策略（`findDirtyRange(...)` 的一格缓冲）。
- 脏区之后的 zone 会通过递归深拷贝完成位置平移后再复用。

`updateIncremental(...)` 目前按“单次 edit”设计。若你的编辑器一次提交多段编辑，可以按应用顺序连续调用多次
（或在外层把多段 edit 合并成一次大的 edit）。

#### 错误处理

`updateIncremental(...)` 会校验 `edit` 与 `newSource` 是否一致，不一致会抛出 `IncrementalUpdateError`
（本质是一个 `Error`，额外带 `code` 字段，便于调用方分类处理）。

如果你不希望编辑器代码里到处 `try/catch`，建议用 `tryUpdateIncremental(...)`：

```ts
import { tryUpdateIncremental } from "yume-dsl-rich-text";

const result = tryUpdateIncremental(doc, edit, newSource);
if (!result.ok) {
  // result.error.code:
  // - "INVALID_EDIT_RANGE"
  // - "NEW_SOURCE_LENGTH_MISMATCH"
  // - "EDIT_TEXT_MISMATCH"
  // - "UNKNOWN"
} else {
  doc = result.value;
}
```

code 含义：

- `INVALID_EDIT_RANGE`：offsets 对旧文本非法（负数、反向、越界）。
- `NEW_SOURCE_LENGTH_MISMATCH`：`newSource.length` 与 edit delta 不匹配。
- `EDIT_TEXT_MISMATCH`：`edit.newText` 与 `newSource` 在 `startOffset` 处的切片不一致。
- `UNKNOWN`：非预期异常（实现 bug 或外部异常）。

#### 性能说明

为了保持纯数据对象语义，脏区右侧未命中的 zones 会在 `updateIncremental(...)` 中通过
`shiftZone` -> `shiftNode` 递归深拷贝并重算位置：

- 返回值里不会出现 `Proxy` 包装节点。
- `position` 在更新阶段就会完整物化。
- 代价是：大文档头部编辑时，右侧未变子树仍可能出现 O(右侧子树大小) 的复制成本。

如果实际工作负载长期集中在“大文档头部编辑”，更高层的策略通常更划算：

- 先用 `tryUpdateIncremental(...)` 走常规增量路径。
- 若发现增量频繁触发大规模右侧复制，直接全量 `parseIncremental(...)` 反而更快。

### 类型

```ts
type IncrementalParseOptions = Omit<StructuralParseOptions, "trackPositions" | "baseOffset" | "tracker">;

interface IncrementalEdit {
  startOffset: number;
  oldEndOffset: number; // 不包含；基于旧文本
  newText: string;
}

interface IncrementalDocument {
  source: string;
  zones: Zone[];
  tree: StructuralNode[];
  parseOptions?: IncrementalParseOptions;
}
```

## 示例：编辑器更新循环

```ts
import { createParser } from "yume-dsl-rich-text";
import {
  parseIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";

const handlers = {/* ... */};
const parser = createParser({ handlers });

// structural 门控配置应与运行时解析器保持一致。
let doc = parseIncremental(initialText, { handlers });

function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
  return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

function onEdit(startOffset: number, oldEndOffset: number, newText: string) {
  const newSource = applyEdit(doc.source, startOffset, oldEndOffset, newText);

  const result = tryUpdateIncremental(
    doc,
    { startOffset, oldEndOffset, newText },
    newSource,
  );

  if (!result.ok) {
    // 推荐回退：直接全量重建快照（多数情况是 edit/newSource 不一致导致）。
    doc = parseIncremental(newSource, doc.parseOptions);
    return;
  }

  doc = result.value;
  // doc.tree / doc.zones 已更新，可驱动高亮 / outline / lint。
}
```

注意：若你在 `parseIncremental(...)` 时传过 `options`，`updateIncremental(...)` 会默认复用 `doc.parseOptions`。

## 与 `parseSlice`（token-walker）配合

常见编辑器管线：

1. 用 `updateIncremental(...)` 或 `tryUpdateIncremental(...)` 维护最新的 structural（`doc.tree`）。
2. 用结构查询（例如 `yume-dsl-token-walker` 的 `nodeAtOffset` / `enclosingNode`）定位区域。
3. 调 `parseSlice(fullText, node.position, parser, tracker)` 只把该区域重解析成 `TextToken[]`，再做 handler
   materialize / 渲染。

这样可以把“重渲染”和“handler 语义层开销”限制在被编辑的局部范围内。
