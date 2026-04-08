# 增量解析

[性能](zh-CN-性能) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

`parseStructural(...)` 已经很快，但在编辑器工作流里，你通常不希望每次按键都做一次全量 structural 扫描。
本页介绍 `yume-dsl-rich-text` 新增的“增量 structural 缓存”API。

> ⚠️ **实验性 API（Experimental）**
>
> `parseIncremental(...)` / `updateIncremental(...)` / `tryUpdateIncremental(...)` 目前属于实验性质能力。
> 语义与性能策略可能在后续小版本继续调整。生产接入建议始终保留“失败即全量回退”的兜底路径。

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

---

## 快速开始（编辑器接入）

**推荐用法：** 把 `IncrementalDocument` 当作编辑器的“结构缓存”，每次编辑优先走 `tryUpdateIncremental(...)`，失败就全量回退
`parseIncremental(...)`。

下面的示例假设你的编辑器已经能提供三元组 `(startOffset, oldEndOffset, newText)` 以及编辑后的整篇 `newSource`：

```ts
import { createParser } from "yume-dsl-rich-text";
import {
  parseIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";

// 运行时解析器（渲染/导出）用的 handlers
const handlers = {/* ... */};
const dsl = createParser({ handlers });

// structural 缓存：用于高亮/outline/lint/增量管线
let doc = parseIncremental(initialText, { handlers });

function onEdit(startOffset: number, oldEndOffset: number, newText: string, newSource: string) {
  const result = tryUpdateIncremental(
    doc,
    { startOffset, oldEndOffset, newText },
    newSource,
    // 通常不需要传；不传会复用 doc.parseOptions
    undefined,
  );

  if (!result.ok) {
    // 失败就回退全量重建：简单、稳定、也便于打日志
    doc = parseIncremental(newSource, doc.parseOptions);
    return;
  }

  doc = result.value;
  // doc.tree / doc.zones 可用于：
  // - 结构高亮
  // - outline
  // - lint（结构级）
  // - 给 token-walker 定位切片范围
}
```

### 如果你没有 `newSource`

增量 API 需要 `newSource`（整篇文本）。大多数编辑器本身就持有它，所以直接传进来即可。

如果你确实只有 `(startOffset, oldEndOffset, newText)`，可以在调用方先把 `newSource` 拼出来：

```ts
function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
  return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

const newSource = applyEdit(doc.source, startOffset, oldEndOffset, newText);
const result = tryUpdateIncremental(doc, { startOffset, oldEndOffset, newText }, newSource);
```

## API 一览

```ts
import {
  parseIncremental,
  updateIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";
```

一句话对比：

| API | 推荐程度 | 干嘛的 |
|-----|----------|--------|
| `parseIncremental(source, options?)` | 必须 | 构建初始快照（`source`/`tree`/`zones`/`parseOptions`） |
| `tryUpdateIncremental(doc, edit, newSource, options?)` | **推荐** | 不抛异常的更新入口：返回 `{ok:true,value}` 或 `{ok:false,error}` |
| `updateIncremental(doc, edit, newSource, options?)` | 可选 | 抛异常版本，适合你已经有统一异常边界的场景 |

注意点（用法层面）：

- `trackPositions` 在增量路径中会被**内部强制开启**，不需要、也不能在 options 里关掉。
- `edit.startOffset` / `edit.oldEndOffset` 是**旧文本 `doc.source`** 的 offset，且 `oldEndOffset` 是 exclusive。
- `newSource` 必须是编辑后的整篇文本（此 API 不会替你“应用 edit”）。

## 错误处理（推荐用 `tryUpdateIncremental`）

`tryUpdateIncremental(...)` 返回 `IncrementalUpdateResult`，其中 `error.code` 用于分类处理。

```ts
const result = tryUpdateIncremental(doc, edit, newSource);
if (!result.ok) {
  const code = result.error.code;
  if (
    code === "INVALID_EDIT_RANGE" ||
    code === "NEW_SOURCE_LENGTH_MISMATCH" ||
    code === "EDIT_TEXT_MISMATCH"
  ) {
    // 调用方传参不一致：直接全量回退最省心
    doc = parseIncremental(newSource, doc.parseOptions);
  } else if (code === "UNKNOWN") {
    // 可能是实现 bug 或外部异常：建议记录 source/edit 方便复现
    doc = parseIncremental(newSource, doc.parseOptions);
  }
}
```

code 含义（实用版）：

- `INVALID_EDIT_RANGE`：offsets 对旧文本非法（负数、反向、越界）。
- `NEW_SOURCE_LENGTH_MISMATCH`：`newSource.length` 与 edit delta 不匹配。
- `EDIT_TEXT_MISMATCH`：`edit.newText` 与 `newSource` 在 `startOffset` 处的切片不一致。
- `UNKNOWN`：非预期异常（实现 bug 或外部异常）。

## 多段编辑（IME / 格式化 / 协作合并）

增量接口是“一次调用对应一个 edit”。如果编辑器一次提交多段 patch，有两种常见做法：

1. 按编辑器应用顺序逐个调用 `tryUpdateIncremental(...)`，每一步都传对应的 `newSource`。
2. 在编辑器层把多段 patch 合并成一个大的 `(startOffset, oldEndOffset, newText)`，然后只调用一次。

建议优先选 1：出错定位更容易（哪一步开始不一致一眼就能看到）。

## 与 `parseSlice`（token-walker）配合

最常见的增量管线是“结构缓存负责定位，token-walker 负责局部 token 化”：

1. 用 `tryUpdateIncremental(...)` 维护最新的 `doc.tree` / `doc.zones`。
2. 用结构查询（例如 `yume-dsl-token-walker` 的 `nodeAtOffset` / `enclosingNode`）找“应该重算 tokens 的范围”。
3. 调 `parseSlice(fullText, node.position, dsl, tracker)` 只把该范围重解析成 `TextToken[]`，再做渲染或更细粒度 lint。

这条链路的关键是：`doc.tree` 的 `position` 一定回指整篇 `newSource`（增量内部强制 trackPositions）。

## 性能建议（怎么用才快）

这个实现的取舍是“返回值保持纯数据对象语义”，因此右侧未命中的结构会做深拷贝平移位置。

实践建议：

- 文档很大且编辑点经常在头部：不要迷信增量，直接全量 `parseIncremental(...)` 可能更快。
- 文档很大但编辑点局部、且你后续只需要局部 token：组合 `parseSlice(...)` 往往收益最大。
- 把 options 当作不可变配置：`parseIncremental` 会把 options 做浅快照存进 `doc.parseOptions`，避免“调用方后续 mutate options 导致幽灵行为”。

## 常见坑（踩一次就会记住）

- `oldEndOffset` 是 exclusive，不是 inclusive。
- offsets 都是 JavaScript 字符串 offset（UTF-16 code units），不是 “字符数 / rune count”。
- `edit.newText` 必须和 `newSource` 对得上；如果你传了“长度对了但内容不是这个 edit”，会直接报 `EDIT_TEXT_MISMATCH`。
- raw/block 语法依赖真实换行：如果你在测试里写 `"\\n"`（反斜杠+n）而不是 `"\n"`，解析行为会完全不同。

## 边界规则（`updateIncremental`）

增量更新不是任意窗口重算，而是按 `Zone[]` 做边界稳定。当前实现可以按下面规则理解：

1. **初始脏区（zone 级）：**
   - 若 edit 与已有 zone 相交：初始范围为“相交区间 + 左 1 zone + 右 1 zone”。
   - 若 edit 为纯插入且无相交：初始范围取“插入点两侧相邻 zone”。
2. **左边界固定：**
   - 左侧只保守回看 1 个 zone，不会继续向左扩。
   - 若你的编辑可能影响更左侧解析状态（跨多 zone），应直接全量回退。
3. **右边界稳定扩展：**
   - 重解析当前脏区后，若“重解析末端 offset”与“当前脏区右端 offset”不一致，则继续向右扩 1 zone。
   - 直到右边界稳定，或到达文档末尾。
4. **扩展预算保护：**
   - 右扩过程中有累计重解析字节预算；超过阈值会自动回退全量 `parseIncremental(...)`，避免异常场景反复扩窗。
5. **快照异常回退：**
   - 若输入快照异常（例如 `zones` 为空、尾部 coverage 异常），会直接回退全量重建。

实务建议：编辑器集成中把 `tryUpdateIncremental(...)` 当“尝试路径”，把 `parseIncremental(...)` 当“必达路径”。

## 导出（类型）

```ts
import {
  parseIncremental,
  updateIncremental,
  tryUpdateIncremental,
} from "yume-dsl-rich-text";

import type {
  IncrementalDocument,
  IncrementalEdit,
  IncrementalParseOptions,
  IncrementalUpdateErrorCode,
  IncrementalUpdateError,
  IncrementalUpdateResult,
} from "yume-dsl-rich-text";
```
