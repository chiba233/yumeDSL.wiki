# 增量解析

[性能](zh-CN-性能) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

`parseStructural(...)` 已经很快，但在编辑器工作流里，你通常不希望每次按键都做一次全量 structural 扫描。
本页介绍 `yume-dsl-rich-text` 新增的“增量 structural 缓存”API。

> 🚨🚨 **实验性 API（高变化面）** 🚨🚨
>
> `createIncrementalSession(...)` / `parseIncremental(...)`
> 均属于实验能力，小版本内可能出现签名/行为/策略调整。
>
> 生产接入规则：必须保留并验证“可随时全量重建”的兜底路径。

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

**推荐用法：** 通过 `createIncrementalSession(...)` 创建会话，然后每次编辑调用
`session.applyEdit(...)`。它会在保证语义正确的前提下尽量走增量，必要时自动全量回退。

下面的示例假设你的编辑器已经能提供三元组 `(startOffset, oldEndOffset, newText)` 以及编辑后的整篇 `newSource`：

```ts
import {createParser} from "yume-dsl-rich-text";
import {
    createIncrementalSession,
} from "yume-dsl-rich-text";

// 运行时解析器（渲染/导出）用的 handlers
const handlers = {/* ... */};
const dsl = createParser({handlers});

// 1) 可选：先构建一次初始快照（用于首帧结构缓存/调试/基线持久化）
const initialDoc = parseIncremental(initialText, {handlers});

// 2) 推荐：用 session 维护后续编辑
const session = createIncrementalSession(
    initialDoc.source,
    {handlers},
    {
        strategy: "auto",
        maxEditRatioForIncremental: 0.2,
        sampleWindowSize: 24,
        minSamplesForAdaptation: 6,
        maxFallbackRate: 0.35,
        switchToFullMultiplier: 1.1,
        fullPreferenceCooldownEdits: 12,
    },
);

function onEdit(startOffset: number, oldEndOffset: number, newText: string, newSource: string) {
    const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
    const doc = result.doc;
    // result.mode: "incremental" | "full-fallback"
    // result.fallbackReason: 仅 full-fallback 时存在
    // doc.tree / doc.zones 可用于：
    // - 结构高亮
    // - outline
    // - lint（结构级）
    // - 给 token-walker 定位切片范围
}
```

## 最新版本（1.2.3）直接可用写法

按下面模式直接使用：

1）**推荐（session-first）**

```ts
const session = createIncrementalSession(initialSource, {handlers});
const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
const doc = result.doc;
```

`1.2.3` 起，low-level updater 不再公开导出，公共接入请使用 session API。

### 如果你没有 `newSource`

增量 API 需要 `newSource`（整篇文本）。大多数编辑器本身就持有它，所以直接传进来即可。

如果你确实只有 `(startOffset, oldEndOffset, newText)`，可以在调用方先把 `newSource` 拼出来：

```ts
function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
    return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

const previous = session.getDocument();
const newSource = applyEdit(previous.source, startOffset, oldEndOffset, newText);
const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
```

## API 一览

```ts
import {
    createIncrementalSession,
    parseIncremental,
} from "yume-dsl-rich-text";
```

### 当前版本（1.2.3）精确签名

```ts
parseIncremental(
  source: string,
  options?: IncrementalParseOptions,
): IncrementalDocument

createIncrementalSession(
  source: string,
  options?: IncrementalParseOptions,
  sessionOptions?: IncrementalSessionOptions,
): {
  getDocument: () => IncrementalDocument;
  applyEdit: (
    edit: IncrementalEdit,
    newSource: string,
    options?: IncrementalParseOptions,
  ) => {
    doc: IncrementalDocument;
    mode: "incremental" | "full-fallback";
    fallbackReason?:
      | "INVALID_EDIT_RANGE"
      | "NEW_SOURCE_LENGTH_MISMATCH"
      | "EDIT_TEXT_MISMATCH"
      | "UNKNOWN"
      | "INTERNAL_FULL_REBUILD"
      | "FULL_ONLY_STRATEGY"
      | "AUTO_COOLDOWN"
      | "AUTO_LARGE_EDIT";
  };
  rebuild: (newSource: string, options?: IncrementalParseOptions) => IncrementalDocument;
}
```

一句话对比：

| API                                                           | 推荐程度     | 干嘛的                                                   |
|---------------------------------------------------------------|----------|-------------------------------------------------------|
| `createIncrementalSession(source, options?, sessionOptions?)` | **默认推荐** | 会话级安全入口（`applyEdit` 自动回退 + 自适应策略）                     |
| `parseIncremental(source, options?)`                          | 必须       | 构建初始快照（`source`/`tree`/`zones`/`parseOptions`）        |

注意点（用法层面）：

- `trackPositions` 在增量路径中会被**内部强制开启**，不需要、也不能在 options 里关掉。
- `edit.startOffset` / `edit.oldEndOffset` 是**旧文本 `doc.source`** 的 offset，且 `oldEndOffset` 是 exclusive。
- `newSource` 必须是编辑后的整篇文本（此 API 不会替你“应用 edit”）。
- `sessionOptions.strategy` 支持 `"auto"`（默认）、`"incremental-only"`、`"full-only"`。

## `parseIncremental(...)` 契约（你可以依赖什么）

`parseIncremental(source, options?)` 是增量流程的“初始快照构建器”。

```ts
const doc = parseIncremental(source, options);
```

返回的 `doc` 保证：

- `doc.source` 与输入 `source` 完全一致。
- `doc.tree` 来自 structural parse，且内部强制 `trackPositions: true`。
- `doc.zones` 由 `buildZones(doc.tree)` 构建。
- zone 使用到的节点都携带源码位置（offset/line/column），并且坐标系基于 `doc.source`。

`options` 行为说明：

- `trackPositions` 在该路径会被忽略/覆盖为 `true`。
- `options` 会存成内部快照（`handlers` 中 plain object/array 字段会做递归快照）。
- 后续增量复用会比较内部 options fingerprint（按 parser 有效行为：syntax/forms/handler 函数身份）。
- 每次传入新的 `options` 对象但行为等价时，不会强制触发全量回退。
- 只要在 `applyEdit(...)` 传入了 `options`，会话仍会捕获并继承这次传入的快照。

建议用法：

1. 首次加载文档时调用一次 `parseIncremental(...)`。
2. 把返回的 `doc` 作为结构缓存基线。
3. 后续每次编辑通过 `createIncrementalSession(...).applyEdit(...)` 安全推进缓存。

## 版本差异（增量 API）

| 版本      | 变化点                                                                          | 接入影响                                    |
|---------|------------------------------------------------------------------------------|-----------------------------------------|
| `1.2.0` | 首次引入 `parseIncremental` 与 low-level 更新辅助能力                               | 增量 structural 缓存能力首次可用                    |
| `1.2.1` | 新增 `createIncrementalSession(...)` 与 auto 自适应策略（`mode`/`fallbackReason`）     | 推荐从“手动 low-level”切到“session-first”      |
| `1.2.2` | 新增右侧复用 seam probe、安全指纹校验、内部全量重建统计路径                                          | 内部正确性更稳但可能更保守                         |
| `1.2.3` | 从公共导出面移除 low-level updater（`updateIncremental` / `tryUpdateIncremental`），并精简 session-only 的类型导出（`IncrementalSession`、`IncrementalSessionApplyMode`、`IncrementalSessionApplyResult`、`IncrementalSessionFallbackReason`、`IncrementalSessionStrategy`）；options 指纹（`optionsFingerprint`）改为内部非公开状态 | 公共接入改为 session-first；调用方依赖 `createIncrementalSession(...)` 返回值自动推导，而不是导入 session-only 类型别名，同时不再依赖 `IncrementalDocument` 的指纹字段 |

若你使用旧文档或历史示例，请先对齐本地安装版本再套用代码。

## `createIncrementalSession` 语义细节

`createIncrementalSession(...)` 返回的是一个基于闭包的状态容器。内部维护一份可变的 `currentDoc`，
并暴露三个方法：

- `getDocument()`：读取当前快照
- `applyEdit(edit, newSource, options?)`：应用一次编辑并推进内部快照
- `rebuild(newSource, options?)`：强制全量重建并替换内部快照

也就是说，调用方不需要手动在每次编辑间传递 `doc`。

### 策略行为

- `strategy: "incremental-only"`：
    - 优先走底层增量更新
    - 仅在底层更新失败时回退全量
- `strategy: "full-only"`：
    - 始终全量重建
    - `fallbackReason` 固定为 `FULL_ONLY_STRATEGY`
- `strategy: "auto"`（默认）：
    - 大编辑会直接全量
    - 可能进入临时“全量优先”冷却窗口
    - 非冷却期优先尝试增量

### `applyEdit` 决策流程图

```mermaid
flowchart TD
    A[applyEdit edit newSource] --> B{strategy}
    B -->|full - only| C[全量重建]
    C --> C1[返回 mode full-fallback reason FULL_ONLY_STRATEGY]
    B -->|auto 或 incremental - only| D{auto 且 editRatio > maxEditRatioForIncremental}
    D -->|是| E[全量重建]
    E --> E1[返回 mode full-fallback reason AUTO_LARGE_EDIT]
    D -->|否| F{auto 且处于全量优先冷却窗口}
    F -->|是| G[全量重建]
    G --> G1[返回 mode full-fallback reason AUTO_COOLDOWN]
    F -->|否| H[执行内部增量更新尝试]
    H -->|ok| I[更新 currentDoc]
    I --> I1[返回 mode incremental]
    H -->|error| J[全量重建]
    J --> J1[返回 mode full-fallback reason error.code]
```

### Auto 策略默认值

| 选项                            | 默认值    | 作用                                                       |
|-------------------------------|--------|----------------------------------------------------------|
| `maxEditRatioForIncremental`  | `0.2`  | 若 `max(替换长度, 插入长度) / 旧文档长度` 超过阈值，直接全量（`AUTO_LARGE_EDIT`） |
| `sampleWindowSize`            | `24`   | 自适应统计的滑动窗口大小                                             |
| `minSamplesForAdaptation`     | `6`    | 启动自适应判断所需最小样本数                                           |
| `maxFallbackRate`             | `0.35` | 窗口内回退率超过阈值时，切入全量优先冷却                                     |
| `switchToFullMultiplier`      | `1.1`  | 若“增量平均耗时 > 全量平均耗时 * 倍率”，切入全量优先冷却                         |
| `fullPreferenceCooldownEdits` | `12`   | 冷却窗口编辑次数（期间 `AUTO_COOLDOWN`）                             |

### `fallbackReason` 对照

- 底层更新校验/一致性失败：
    - `INVALID_EDIT_RANGE`
    - `NEW_SOURCE_LENGTH_MISMATCH`
    - `EDIT_TEXT_MISMATCH`
    - `UNKNOWN`
- 策略触发的回退：
    - `AUTO_LARGE_EDIT`
    - `AUTO_COOLDOWN`
    - `FULL_ONLY_STRATEGY`
    - `INTERNAL_FULL_REBUILD`

### 内部全量重建的统计语义（auto 策略）

内部增量更新在受保护路径上可能会改走全量 `parseIncremental(...)`
（例如 seam probe 拒绝、options 指纹不兼容、快照异常、扩展预算触发）。

这类场景下，`session.applyEdit(...)` 会返回 `mode: "full-fallback"`，并给出
`fallbackReason: "INTERNAL_FULL_REBUILD"`，让外部监控/benchmark 与真实执行一致。

## 结果处理（会话 API）

`session.applyEdit(...)` 默认不抛异常，返回结构化结果。

```ts
const result = session.applyEdit(edit, newSource);
if (result.mode === "full-fallback") {
    console.log(result.fallbackReason);
}
```

常见 `fallbackReason`：

- `INVALID_EDIT_RANGE`：offsets 对旧文本非法（负数、反向、越界）。
- `NEW_SOURCE_LENGTH_MISMATCH`：`newSource.length` 与 edit delta 不匹配。
- `EDIT_TEXT_MISMATCH`：`edit.newText` 与 `newSource` 在 `startOffset` 处的切片不一致。
- `UNKNOWN`：非预期异常（实现 bug 或外部异常）。
- `AUTO_LARGE_EDIT`：`auto` 策略判定本次编辑比例过大，直接全量。
- `AUTO_COOLDOWN`：`auto` 策略暂时进入全量偏好冷却窗口。
- `FULL_ONLY_STRATEGY`：由 `strategy: "full-only"` 强制全量。
- `INTERNAL_FULL_REBUILD`：增量保护路径内部升级为全量重建。

## 多段编辑（IME / 格式化 / 协作合并）

增量接口是“一次调用对应一个 edit”。如果编辑器一次提交多段 patch，有两种常见做法：

1. 按编辑器应用顺序逐个调用 `session.applyEdit(...)`，每一步都传对应的 `newSource`。
2. 在编辑器层把多段 patch 合并成一个大的 `(startOffset, oldEndOffset, newText)`，然后只调用一次。

建议优先选 1：出错定位更容易（哪一步开始不一致一眼就能看到）。

## 与 `parseSlice`（token-walker）配合

最常见的增量管线是“结构缓存负责定位，token-walker 负责局部 token 化”：

1. 用 `session.applyEdit(...)` 维护最新的 `doc.tree` / `doc.zones`。
2. 用结构查询（例如 `yume-dsl-token-walker` 的 `nodeAtOffset` / `enclosingNode`）找“应该重算 tokens 的范围”。
3. 调 `parseSlice(fullText, node.position, dsl, tracker)` 只把该范围重解析成 `TextToken[]`，再做渲染或更细粒度 lint。

这条链路的关键是：`doc.tree` 的 `position` 一定回指整篇 `newSource`（增量内部强制 trackPositions）。

## 性能建议（怎么用才快）

这个实现的取舍是“返回值保持纯数据对象语义”，因此右侧未命中的结构会做深拷贝平移位置。

实践建议：

- 文档很大且编辑点经常在头部：不要迷信增量，直接全量 `parseIncremental(...)` 可能更快。
- 文档很大但编辑点局部、且你后续只需要局部 token：组合 `parseSlice(...)` 往往收益最大。
- 把 options 当作不可变配置：`parseIncremental` 会把 options 做浅快照存进 `doc.parseOptions`，避免“调用方后续 mutate
  options 导致幽灵行为”。

## 常见坑（踩一次就会记住）

- `oldEndOffset` 是 exclusive，不是 inclusive。
- offsets 都是 JavaScript 字符串 offset（UTF-16 code units），不是 “字符数 / rune count”。
- `edit.newText` 必须和 `newSource` 对得上；如果你传了“长度对了但内容不是这个 edit”，会直接报 `EDIT_TEXT_MISMATCH`。
- raw/block 语法依赖真实换行：如果你在测试里写 `"\\n"`（反斜杠+n）而不是 `"\n"`，解析行为会完全不同。

## 边界规则（内部 updater）

增量更新不是任意窗口重算，而是按 `Zone[]` 做边界稳定。当前实现可以按下面规则理解：

1. **初始脏区（zone 级）：**
    - 若 edit 与已有 zone 相交：初始范围为“相交区间 + 左 1 zone + 右 1 zone”。
    - 若 edit 为纯插入且无相交：初始范围取“插入点两侧相邻 zone”。
2. **右边界稳定扩展：**
    - 重解析当前脏区后，若“重解析末端 offset”与“当前脏区右端 offset”不一致，则继续向右扩 1 zone。
    - 直到右边界稳定，或到达文档末尾。
3. **右接缝 probe 复用校验：**
    - 右侧 zone 复用必须通过 seam probe。
    - probe 不通过会直接全量回退。
4. **扩展预算保护：**
    - 右扩过程中有累计重解析字节预算；超过阈值会自动回退全量 `parseIncremental(...)`，避免异常场景反复扩窗。
5. **快照异常回退：**
    - 若输入快照异常（例如 `zones` 为空、尾部 coverage 异常），会直接回退全量重建。

实务建议：公共接入默认并仅使用 `createIncrementalSession(...)`。

## 导出（类型）

```ts
import {
    createIncrementalSession,
    parseIncremental,
} from "yume-dsl-rich-text";

import type {
    IncrementalDocument,
    IncrementalEdit,
    IncrementalParseOptions,
    IncrementalSessionOptions,
} from "yume-dsl-rich-text";
```

## 类型速查（字段级）

增量类型的公开导出面会尽量保持最小；session 相关类型默认建议通过 `createIncrementalSession(...)` 的返回值推导，
以保证类型安全同时减少需要手动 import 的类型数量。

实务中 `createIncrementalSession(...)` 的返回值通常会被 TypeScript 自动推导出来，不需要手动声明额外的 session 类型名。

本节其余部分仍会给出字段级语义，方便阅读与对齐实现。

### `IncrementalEdit`

针对上一次快照文本（`doc.source`）的一次编辑：

```ts
export interface IncrementalEdit {
  startOffset: number;
  oldEndOffset: number; // exclusive，基于旧文本 offsets
  newText: string;
}
```

注意：

- `startOffset` / `oldEndOffset` 是基于旧文本（`session.getDocument().source`）的 offset。
- `newText` 必须与 `newSource.slice(startOffset, startOffset + newText.length)` 一致，否则会触发回退原因 `EDIT_TEXT_MISMATCH`。

### `IncrementalDocument`

结构缓存快照：

```ts
export interface IncrementalDocument {
  source: string;
  zones: Zone[];
  tree: StructuralNode[];
  parseOptions?: IncrementalParseOptions;
}
```

字段语义：

- `source`：快照对应的整篇文本。
- `tree`：顶层 `StructuralNode[]`（增量路径内部强制 `trackPositions: true`）。
- `zones`：由 `buildZones(tree)` 得到的 `Zone[]`（按顶层节点做连续分组）。
- `parseOptions`：传入 options 的内部快照（用于跨 edit 继承与兼容性判断）。
- options 兼容性指纹由内部状态维护，不属于公开字段。

### `IncrementalParseOptions`

`parseIncremental(...)` / `createIncrementalSession(...)` / `session.applyEdit(...)` 接受的 options 类型：

```ts
export type IncrementalParseOptions = Omit<
  StructuralParseOptions,
  "trackPositions" | "baseOffset" | "tracker"
>;
```

要点：

- `trackPositions` 在增量路径会被内部强制开启（这里无法关闭）。
- `baseOffset` / `tracker` 是增量切片更新的内部参数，不由调用方传入。
- 尽量保持 `handlers` 的引用稳定，可提升增量复用命中率。

### 会话对象

`createIncrementalSession(...)` 返回一个 correctness-first 的会话对象，内部维护当前快照，并提供：

- `getDocument(): IncrementalDocument`：读取当前快照。
- `applyEdit(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)`：应用一次编辑并推进快照。
- `rebuild(newSource: string, options?: IncrementalParseOptions): IncrementalDocument`：强制全量重建并替换快照。

说明：

- `applyEdit(...)` 默认不抛异常，返回结构化结果（`doc`、`mode`、可选 `fallbackReason`）。
- `rebuild(...)` 会执行全量 `parseIncremental(...)` 并替换当前快照。

### `applyEdit` 的 `mode` 取值

`result.mode` 是一个字符串，含义如下：

- `"incremental"`：本次调用通过增量路径推进成功。
- `"full-fallback"`：本次调用直接基于 `newSource` 全量重建。

### `strategy` 取值

`sessionOptions.strategy` 是一个字符串：

- `"auto"`：自适应策略（可能因为大编辑或冷却窗口而直接全量）。
- `"incremental-only"`：优先尝试增量，失败才全量回退。
- `"full-only"`：始终全量重建。

### `fallbackReason` 取值

`result.fallbackReason` 仅当 `mode === "full-fallback"` 时存在。

常见取值：

- `INVALID_EDIT_RANGE`：offsets 对旧 `doc.source` 非法（负数、反向、越界）。
- `NEW_SOURCE_LENGTH_MISMATCH`：`newSource.length` 与 edit delta 不匹配。
- `EDIT_TEXT_MISMATCH`：`edit.newText` 与 `newSource` 在 `startOffset` 处切片不一致。
- `UNKNOWN`：非预期异常（实现 bug 或外部异常）。
- `FULL_ONLY_STRATEGY`：由 `strategy: "full-only"` 强制全量。
- `AUTO_COOLDOWN`：`auto` 策略处于全量偏好冷却窗口。
- `AUTO_LARGE_EDIT`：`auto` 策略判定编辑比例过大。
- `INTERNAL_FULL_REBUILD`：增量保护路径内部升级为全量重建。

### `IncrementalSessionOptions`

```ts
export interface IncrementalSessionOptions {
  strategy?: "auto" | "incremental-only" | "full-only";
  sampleWindowSize?: number;
  minSamplesForAdaptation?: number;
  maxFallbackRate?: number;
  switchToFullMultiplier?: number;
  fullPreferenceCooldownEdits?: number;
  maxEditRatioForIncremental?: number;
}
```

这些参数主要影响 `"auto"` 的自适应行为；默认值与行为见上文表格。

### `applyEdit` 返回字段

`applyEdit(...)` 返回一个对象，包含字段：

- `doc`：调用后最新的快照。
- `mode`：`"incremental"` 或 `"full-fallback"`。
- `fallbackReason`：仅当 `mode === "full-fallback"` 时存在。
