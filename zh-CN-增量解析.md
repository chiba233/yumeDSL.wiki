# 增量解析

[性能](zh-CN-性能) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

`parseStructural(...)` 已经很快，但在编辑器工作流里，你通常不希望每次按键都做一次全量 structural 扫描。
本页介绍 `yume-dsl-rich-text` 新增的“增量 structural 缓存”API。

它会增量维护：

- `tree`：强制开启 `trackPositions: true` 的 `StructuralNode[]`
- `zones`：由 `buildZones(tree)` 得到的 `Zone[]`

它不是 tree-sitter 那种节点复用；核心策略是“重解析脏区 + 复用未触及的 zone”。

## 什么时候用

- 文档较大（几十 KB 以上），并且你在编辑器里按键级别反复跑 structural parse。
- 你需要维护一个稳定的 `StructuralNode[]` + `Zone[]` 缓存，驱动高亮、outline、lint、增量管线等。
- 你希望把 structural 缓存与 `yume-dsl-token-walker` 的 `parseSlice(...)` 组合，实现“只重解析被编辑区域”的
  `TextToken[]` 生成。

如果你已经能定位到需要重解析的区域，并且只需要 substring parse，那么单用 `parseSlice(...)` 往往就够了。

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
- 脏区之后的 zone 会复用，并用“懒投影”按需平移位置（update 时不做递归深拷贝）。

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

#### 性能说明（懒投影）

为了让按键级更新尽量接近 O(脏区大小)，脏区右侧未命中的 zones 不会在 `updateIncremental(...)` 时递归复制整棵子树。
它们会被包上一层“懒投影”：

- 对外返回的结构节点是 `Proxy` 包装对象。
- 访问 `position`（以及嵌套的 `args` / `children`）时，才用新文本的 `tracker` + edit delta 计算新坐标。
- 代价是：你后续遍历右侧未变子树时才会付出位置重投影的成本。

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

1. 用 `updateIncremental(...)` 维护最新的 structural（`doc.tree`）。
2. 用结构查询（例如 `yume-dsl-token-walker` 的 `nodeAtOffset` / `enclosingNode`）定位区域。
3. 调 `parseSlice(fullText, node.position, parser, tracker)` 只把该区域重解析成 `TextToken[]`，再做 handler
   materialize / 渲染。

这样可以把“重渲染”和“handler 语义层开销”限制在被编辑的局部范围内。
