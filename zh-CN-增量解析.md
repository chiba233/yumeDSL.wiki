# 增量解析

[性能](zh-CN-性能) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

`parseStructural(...)` 已经很快，但在编辑器场景里，每敲一个键就跑一遍全量 structural 扫描——这开销你肯定不想要。这一页聊的就是
`yume-dsl-rich-text` 提供的"增量 structural 缓存"API，帮你省掉那些没必要的重复计算。

> `createIncrementalSession(...)` / `parseIncremental(...)` 现在按正式公开 API 文档维护。
> 增量策略和启发式仍会继续优化，但 session-first 合约、结果字段和全量回退语义属于稳定接入面。
> 生产环境依然建议固定版本，并保留一条你自己验证过的全量重建兜底路径。

增量 API 帮你维护两样东西：

- `tree`：强制开启 `trackPositions: true` 的 `StructuralNode[]`
- `zones`：由 `buildZones(tree)` 得到的 `Zone[]`

它跟 tree-sitter 那种节点级复用不是一回事。我们的核心思路是"把脏区重新解析一遍，没碰到的 zone 直接复用"。

## 什么时候用

- 文档比较大（几十 KB 往上），而且你在编辑器里需要按键级别反复跑 structural parse。
- 你想维护一份稳定的 `StructuralNode[]` + `Zone[]` 缓存，拿来驱动高亮、outline、lint、增量管线之类的。
- 你想把 structural 缓存和 `yume-dsl-token-walker` 的 `parseSlice(...)` 组合起来，实现"只重新解析被编辑区域"的
  `TextToken[]` 生成。

如果你已经能定位到需要重解析的区域，而且只需要做 substring parse，那单用 `parseSlice(...)` 往往就够了，不用搬出整套增量机制。

---

## 快速开始（编辑器接入）

**推荐做法：** 用 `createIncrementalSession(...)` 创建一个会话，之后每次编辑调 `session.applyEdit(...)`
。它会在保证语义正确的前提下尽量走增量，实在不行就自动降级全量——你不用操心。

先用人话理解：

- `createIncrementalSession(...)`：日常默认入口（推荐）。
- `parseIncremental(...)`：可选的 low-level 启动工具（只有你要手动持有“初始快照对象”时才需要）。

下面的例子假设你的编辑器已经能提供三元组 `(startOffset, oldEndOffset, newText)` 以及编辑后的完整 `newSource`：

```ts
import {createParser} from "yume-dsl-rich-text";
import {
    createIncrementalSession,
} from "yume-dsl-rich-text";

// 运行时解析器（渲染/导出）用的 handlers
const handlers = {/* ... */};
const dsl = createParser({handlers});

// 1) 默认推荐：直接从 session 开始
const session = createIncrementalSession(
    initialText,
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

## 先用人话理解：`parseIncremental` 和 session 到底是什么

如果你第一次看这套 API，最容易被签名吓到。先别急着抠类型，先用“编辑器一天到晚到底在做什么”这个角度去理解。

你真实的需求通常不是“研究一个增量解析框架”，而是：

1. 我手上有一篇文档
2. 用户改了其中一小段
3. 我想尽量别整篇重算
4. 但又不能算错

这套 API 本质上就是在帮你做这四件事，而且只拆成了两个角色。

### 角色 1（可选 low-level）：`parseIncremental(...)` = “拍一张初始结构快照”

它做的事很简单：

1. 吃进一整篇 `source`
2. 跑一遍 structural parse
3. 把结果整理成一个快照对象 `doc`

这个 `doc` 里主要就三样：

- `doc.source`：当前整篇文本
- `doc.tree`：当前结构树
- `doc.zones`：给增量复用准备的分区信息

你可以把它理解成：

> “先把当前文档拍成一张带分层信息、带位置坐标、带 zone 分区的结构快照。”

它**不负责后续编辑**，它只是把增量系统的“初始状态”建出来。

换句话说：

- 当你明确想手动持有“初始快照对象”时再调它
- 它帮你把“当前全文长什么样”整理成一份结构缓存
- 后面编辑怎么推进，不归它管

所以千万别把 `parseIncremental(...)` 想成“增量更新器”。  
它更像：

> “增量系统的开机自检 + 建档”

### 角色 2：`createIncrementalSession(...)` = “拿着这张快照，持续接收编辑”

这个 API 返回的不是 class，不是神秘对象，本质上就是一个**把当前状态包起来的函数对象**。

如果“闭包”这个词容易让人脑袋打结，那你完全可以暂时把它理解成：

> “内部有个变量叫 `currentDoc`，外面给你几个方法去操作这个变量。”

也就是说，session 内部一直偷偷记着：

- 现在这篇文档的最新 `source`
- 现在这篇文档的最新 `tree`
- 现在这篇文档的最新 `zones`

你每次编辑时，并不是把旧 `doc` 传进传出、自己维护很多版本；而是直接对这个 session 说：

> “你里面那份 currentDoc，帮我推进到下一版。”

你可以把它想成：

> “这里面偷偷保存着一份当前 `doc`，然后给你四个方法去读它、推进它、强制重建它。”

也就是说，session 内部一直记着“当前版本的结构快照”，你每次编辑都交给它，它自己决定：

- 这次能不能走增量
- 要不要直接全量重建
- 要不要顺手给你一份结构化 diff

### 你可以把 session 想成一个很老实的“文档管家”

- `parseIncremental(...)`：可选 low-level 启动（你想自己持有初始快照时再用）
- `getDocument()`：把当前档案拿给你看
- `applyEdit(...)`：根据一次编辑，把档案更新到下一版
- `applyEditWithDiff(...)`：更新档案时，顺手给你一份“这次到底改了哪里”的报告
- `rebuild(...)`：别猜了，整份档案重建

这个心智模型很土，但特别好用，因为它直接对应编辑器接入时你真正关心的事。

### 这 4 个方法分别是干嘛的

#### `getDocument()`

最朴素：**把 session 现在记着的那份快照拿出来给你看**。

适合：

- 读取最新 `doc.source`
- 拿最新 `doc.tree` 做渲染 / outline / lint
- 在你手头没有 `newSource` 时，先取旧文本自己拼新文本

它**不会推进状态**，只是读。

你可以把它理解成：

> “把当前缓存给我看看。”

#### `applyEdit(edit, newSource, options?)`

这是最常用的入口：**推进快照，但不额外算 diff**。

你可以把它理解成：

> “我告诉 session：旧文本的哪一段被替换成了什么，并且把替换后的整篇文本也给你。你负责把内部快照推进到新版本。”

返回值里的：

- `doc`：推进后的最新快照
- `mode`：这次是走了增量，还是全量回退
- `fallbackReason`：为什么回退（如果回退了）

大部分编辑器集成，只用这个就够了。

很多人第一次看这个 API 会疑惑：

> “我都已经把 `newSource` 传进去了，为什么还要再传 `edit`？”

原因是这两个信息不是一回事：

- `edit` 告诉 session：**旧文档里哪一段被替换了**
- `newSource` 告诉 session：**替换完之后整篇文档现在长什么样**

两者一起给，session 才能同时做：

1. 校验你传的编辑有没有自相矛盾
2. 尽量只重算受影响的区域
3. 必要时直接回退成全量

如果只给 `newSource`，它就很难知道“到底哪里变了”；  
如果只给 `edit`，它也没法确认“变完后的整篇文档是不是你以为的那个结果”。

#### `applyEditWithDiff(edit, newSource, options?)`

这是 `applyEdit(...)` 的“带 diff 版”：

- 一样会推进 session 内部快照
- 但会**额外返回一份 `diff`**

适合：

- 局部刷新 UI
- 把 structural 变化同步给外层缓存
- 想知道“这次改动具体动到了哪几个结构节点”

如果你不需要 diff，就别默认上这个版本；直接用 `applyEdit(...)` 更简单。

这里也顺手说清楚一件事：

- `applyEdit(...)` 和 `applyEditWithDiff(...)` 都会推进 session 内部状态
- 区别只在于后者多给你一份 `diff`

所以它不是“只算 diff、不改状态”的观察接口。  
它本质上仍然是一次**真正的编辑提交**。

如果你只是想试试看 diff 长什么样，不想推进真实状态，那就应该：

1. 先自己复制一份 session（或重新建一个）
2. 再在那份副本上调 `applyEditWithDiff(...)`

#### `rebuild(newSource, options?)`

这个很好理解：**别猜了，直接从头重建一份新快照**。

适合：

- 你自己就想强制全量
- 外部状态切换很大，不值得赌增量命中
- 调试 / 重置 / 手工兜底

很多接入方其实会保留两个按钮：

- 平时正常走 `applyEdit(...)`
- 遇到怀疑缓存不对、或者切大配置时，直接 `rebuild(...)`

这不是丢人，这是正常工程手段。

### 一句最实用的接入建议

如果你只是想接编辑器：

1. 首次加载：直接 `createIncrementalSession(...)` 建 `session`
2. `parseIncremental(...)` 仅在 low-level / 启动快照自管场景使用
3. 之后每次编辑都调 `session.applyEdit(...)`
4. 只有在你明确需要“结构化 diff”时才改用 `session.applyEditWithDiff(...)`

先按这个心智模型用起来，后面的签名、字段、fallback reason、内部策略再慢慢看。

### 再说得更白一点：你平时到底该怎么选

#### 只想维护结构缓存

用：

```ts
session.applyEdit(...)
```

#### 想维护结构缓存，而且还想知道“这次变了哪里”

用：

```ts
session.applyEditWithDiff(...)
```

#### 我不信任当前缓存，或者配置切换太大

用：

```ts
session.rebuild(...)
```

#### 只是刚打开文档，先建立第一份缓存

用：

```ts
parseIncremental(...)
```

### 最常见的 3 个误解

#### 误解 1：`parseIncremental(...)` 会自动帮我维护后续状态

不会。它只负责“建第一份快照”。

#### 误解 2：`getDocument()` 返回的是一个历史只读版本库

也不是。它返回的是 **session 当前这版** 快照。  
你下一次 `applyEdit(...)` 之后，再调 `getDocument()`，拿到的就是新的那版。

#### 误解 3：`applyEditWithDiff(...)` 比 `applyEdit(...)` 更“正式”

不是。它只是“多返回一份 diff”。  
如果你不消费 diff，默认还是优先用 `applyEdit(...)`。

### 轻松上手：先把 `createIncrementalSession(...)` 自己讲明白

先别急着看它返回的 4 个方法，先看这个函数本身到底是干嘛的。

```ts
const session = createIncrementalSession(
    source,
    options,
    sessionOptions,
);
```

#### 什么场景用它

- 你不是只解析一次，而是准备**持续接收后续编辑**
- 你在做编辑器、实时预览、IDE 插件、长生命周期文档处理
- 你不想每次都自己手动保存“上一版 doc”

#### 它的作用是什么

它的作用不是“立刻给你更多解析结果”，而是：

> **创建一个长期存活的增量会话。**

这个会话内部会记住“当前这篇文档的最新状态”，后面每次编辑都在这份状态上继续往前推。

#### 为什么要传这些参数

##### `source`

因为 session 得先知道“当前全文是什么”，才能建立第一份内部状态。  
没有这份初始全文，后面就没法判断 edit 是改了哪里。

##### `options?`

因为初始建档时就需要知道解析配置，比如 handlers、depthLimit 一类选项。  
如果初始解析规则都没定，后续增量也无从谈起。

##### `sessionOptions?`

因为有些策略不是“怎么解析文法”，而是“这个 session 怎么跑”。  
它更偏运行期策略，而不是节点语义本身。

#### 它会返回什么

它返回的不是一个“解析结果”，而是一个**会话对象**，里面有 4 个方法：

- `getDocument`
- `applyEdit`
- `applyEditWithDiff`
- `rebuild`

下面一个一个拆开讲，不混着讲。

### `getDocument()`：什么时候用、作用是什么、为什么不用传、会返回什么

```ts
const doc = session.getDocument();
```

#### 什么场景用

- 你想拿当前最新的 `tree`
- 你想拿当前最新的 `source`
- 你准备自己拼 `newSource`
- 你想确认 session 现在推进到哪一版了

#### 作用是什么

它的作用非常单纯：

> **把 session 目前记着的那份最新快照拿出来给你。**

它不做解析，不做推进，不做 diff，只负责“读当前状态”。

#### 为什么不用传参数

因为它不是让你提交新编辑，它只是读取 session 内部已经保存好的当前版本。  
既然只是读，当然不需要额外参数。

#### 会返回什么

返回当前这版 `IncrementalDocument`，也就是当前全文、当前树、当前分区信息那整份快照。

#### 最常见例子

```ts
const previous = session.getDocument();
const nextSource =
    previous.source.slice(0, startOffset) +
    newText +
    previous.source.slice(oldEndOffset);
```

### `applyEdit(...)`：什么时候用、作用是什么、为什么要传这些、会返回什么

```ts
const result = session.applyEdit(
    {startOffset, oldEndOffset, newText},
    newSource,
    options,
);
```

#### 什么场景用

- 正常编辑流程
- 用户敲一个字、删一段、粘贴一块之后
- 你只想把 session 推进到下一版
- 你不需要额外的结构化 diff

#### 作用是什么

它的作用是：

> **根据这次编辑，把 session 从旧版本推进到新版本。**

如果能安全走增量，它就走增量；  
如果判断不适合增量，它就回退到全量重建，但仍然把 session 更新到最新版本。

#### 为什么要传 `edit`

因为 session 需要知道：

> “旧文档里，到底哪一段被替换了？”

这样它才能尽量只重算受影响的区域，而不是盲目重扫全文。

#### 为什么要传 `newSource`

因为 session 不只需要知道“哪里改了”，还需要知道：

> “改完以后，整篇文档现在最终长什么样？”

这是最终真相。  
增量只是一种优化，但落地结果必须以完整的新文本为准。

#### 为什么还有 `options?`

因为有时你希望这一次编辑临时覆盖解析参数。  
比如外面某些配置变了，但你不想整个 session 重建，可以在这次调用里覆盖掉。

#### 会返回什么

返回 `IncrementalSessionApplyResult`，你最常用的是这几个字段：

- `doc`：更新后的最新快照
- `mode`：这次是走增量，还是全量回退
- `fallbackReason`：如果回退了，原因是什么

#### 最常见例子

```ts
const result = session.applyEdit(edit, newSource);

render(result.doc.tree);
updateOutline(result.doc.tree);
```

### `applyEditWithDiff(...)`：什么时候用、作用是什么、为什么要传这些、会返回什么

```ts
const result = session.applyEditWithDiff(
    {startOffset, oldEndOffset, newText},
    newSource,
    options,
);
```

#### 什么场景用

- 你不仅要拿到最新 `doc`
- 还想知道“这次具体改了哪些结构”
- 你在做局部刷新、节点级别失效、局部同步、局部动画或 patch 应用

#### 作用是什么

它的作用是：

> **推进 session 到下一版，并额外给你一份结构化 diff。**

它不是单独的“观察工具”，它仍然是一种真正的编辑提交。

#### 为什么参数和 `applyEdit(...)` 一样

因为它本质上还是在做同一件事：  
**把旧版本推进成新版本。**

只是推进完成后，它会顺手把这次变化整理成 `diff` 一起返回，所以输入当然一样。

#### 会返回什么

返回 `IncrementalSessionApplyWithDiffResult`。

你可以把它理解成：

- 先拿到 `applyEdit(...)` 本来就会返回的那些内容
- 再多一个 `diff`

也就是至少包含：

- `doc`
- `mode`
- `fallbackReason`
- `diff`

#### 最常见例子

```ts
const result = session.applyEditWithDiff(edit, newSource);

refreshChangedPanels(result.diff);
render(result.doc.tree);
```

#### 最重要的提醒

它不是“只看看 diff，不真的提交”。  
它和 `applyEdit(...)` 一样，**会真的推进 session 内部状态**。

### `rebuild(...)`：什么时候用、作用是什么、为什么要传这些、会返回什么

```ts
const doc = session.rebuild(newSource, options);
```

#### 什么场景用

- 你明确想整篇重建
- 你觉得这次编辑跨度太大，不值得赌增量
- 你外部配置变化太大
- 你想手工做一次重置

#### 作用是什么

它的作用是：

> **放弃本次增量复用，直接用新全文重建一份全新的快照，并把 session 状态替换掉。**

#### 为什么要传 `newSource`

因为它要重建的是“新版本全文”，不是旧全文。  
既然要直接重建，当然必须把新全文传进来。

#### 为什么有 `options?`

因为重建时也需要知道解析规则，而且你可能希望这次重建顺手切一组新配置。

#### 会返回什么

返回重建后的 `IncrementalDocument`。

也就是说，它返回的是“新快照本身”，而不是带 `mode` / `fallbackReason` 的 apply result。

#### 最常见例子

```ts
const doc = session.rebuild(nextSource, {handlers});

render(doc.tree);
```

### 最后只记住这一条实际调用顺序

1. `createIncrementalSession(...)`：建长期会话（默认）
2. 平时用 `applyEdit(...)`
3. 需要结构 diff 时改用 `applyEditWithDiff(...)`
4. 不想走增量时用 `rebuild(...)`
5. `parseIncremental(...)` 仅 low-level / 手动快照场景

## 最新版本（1.3.8）直接可用写法

直接按这个模式用就行：

1）**推荐（session-first）**

```ts
const session = createIncrementalSession(initialSource, {handlers});
const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
const doc = result.doc;
```

从 `1.2.3` 开始，low-level updater 不再公开导出了，公共接入请用 session API。

### 如果你没有 `newSource`

增量 API 需要你传 `newSource`（就是编辑后的整篇文本）。大多数编辑器本身就持有这个值，直接传过来就好。

如果你手上确实只有 `(startOffset, oldEndOffset, newText)`，在调用前自己拼一下就行：

```ts
function applyEdit(source: string, startOffset: number, oldEndOffset: number, newText: string) {
    return source.slice(0, startOffset) + newText + source.slice(oldEndOffset);
}

const previous = session.getDocument();
const newSource = applyEdit(previous.source, startOffset, oldEndOffset, newText);
const result = session.applyEdit({startOffset, oldEndOffset, newText}, newSource);
```

### 最短上手版（不想看原理就抄这个）

```ts
const session = createIncrementalSession(source, {handlers});

const result = session.applyEdit(
    {startOffset, oldEndOffset, newText},
    nextSource,
);

render(result.doc.tree);
```

如果你要局部刷新，再改成：

```ts
const result = session.applyEditWithDiff(
    {startOffset, oldEndOffset, newText},
    nextSource,
);

renderIncrementally(result.diff, result.doc.tree);
```

## API 一览

```ts
import {
    createIncrementalSession,
} from "yume-dsl-rich-text";
```

### 当前版本（1.3.8）精确签名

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
    ) => IncrementalSessionApplyResult; // 见下方字段展开
    applyEditWithDiff: (
        edit: IncrementalEdit,
        newSource: string,
        options?: IncrementalParseOptions,
    ) => IncrementalSessionApplyWithDiffResult; // 见下方字段展开
    rebuild: (newSource: string, options?: IncrementalParseOptions) => IncrementalDocument;
}
```

一句话对比：

| API                                                           | 推荐程度     | 干嘛的                                            |
|---------------------------------------------------------------|----------|------------------------------------------------|
| `createIncrementalSession(source, options?, sessionOptions?)` | **默认推荐** | 会话级安全入口（`applyEdit` 自动回退 + 自适应策略）              |
| `parseIncremental(source, options?)`                          | 可选（low-level） | 手动构建初始快照（`source`/`tree`/`zones`/`parseOptions`） |

如果你要拿增量后的结构 diff，不用自己比两棵树，直接调：

```ts
const result = session.applyEditWithDiff({startOffset, oldEndOffset, newText}, newSource);
```

`result.diff` 里包含：

- `isNoop`：当这次编辑没有产生结构 token 变化时为 `true`（`patches` 和 `ops` 都为空）。
- `patches`：顶层 token-index patch 列表（可多段）。
- `unchangedRanges`：顶层稳定岛范围。
- `ops`：路径感知的结构化操作（如 nested `children` / `args` splice、`set-text`、`set-raw-content`）。
- `dirtySpanOld` / `dirtySpanNew`：旧/新源码坐标系下的脏区间。

如果内部无法完成精确 diff 细化，`applyEditWithDiff(...)` 会保守退回成**整树替换型 diff**，仍保证结果可安全消费，不会把
session 更新中断在半路。

为了避免类型名把关键信息藏起来，下面把两个返回类型按字段展开一遍：

```ts
interface IncrementalSessionApplyResult {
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
}

interface IncrementalSessionApplyWithDiffResult extends IncrementalSessionApplyResult {
    diff: TokenDiffResult;
}

interface TokenDiffResult {
    isNoop: boolean;
    patches: Array<{
        kind: "insert" | "remove" | "replace";
        oldRange: { start: number; end: number };
        newRange: { start: number; end: number };
    }>;
    unchangedRanges: Array<{
        oldRange: { start: number; end: number };
        newRange: { start: number; end: number };
    }>;
    ops: Array<
        | {
        kind: "splice";
        path: Array<{ field: "root" | "children" | "args"; index: number }>;
        field: "root" | "children" | "args";
        oldRange: { start: number; end: number };
        newRange: { start: number; end: number };
        oldNodes: StructuralNode[];
        newNodes: StructuralNode[];
    }
        | {
        kind: "set-text" | "set-escape" | "set-raw-content";
        path: Array<{ field: "root" | "children" | "args"; index: number }>;
        oldValue: string;
        newValue: string;
    }
        | {
        kind: "set-implicit-inline-shorthand";
        path: Array<{ field: "root" | "children" | "args"; index: number }>;
        oldValue?: boolean;
        newValue?: boolean;
    }
    >;
    dirtySpanOld: { startOffset: number; endOffset: number };
    dirtySpanNew: { startOffset: number; endOffset: number };
}
```

有几个容易忽略的地方：

- `trackPositions` 在增量路径中会被**内部强制开启**——你不需要手动设，也关不掉。
- `edit.startOffset` / `edit.oldEndOffset` 是**旧文本 `doc.source`** 的 offset，而且 `oldEndOffset` 是 exclusive 的。
- `newSource` 必须是编辑后的整篇文本——这个 API 不会帮你把 edit 应用上去。
- `sessionOptions.strategy` 支持 `"auto"`（默认）、`"incremental-only"`、`"full-only"`。

## `parseIncremental(...)` 契约（low-level 手动启动）

`parseIncremental(source, options?)` 是 low-level 的“初始快照构建器”。
常规编辑器接入请直接用 `createIncrementalSession(...)`。

```ts
const doc = parseIncremental(source, options);
```

拿到的 `doc` 有这些保证：

- `doc.source` 和你传入的 `source` 完全一致。
- `doc.tree` 来自 structural parse，内部强制开了 `trackPositions: true`。
- `doc.zones` 是 `buildZones(doc.tree)` 的结果。
- zone 用到的节点都带着源码位置（offset/line/column），坐标系基于 `doc.source`。

关于 `options` 的行为：

- `trackPositions` 在这条路径会被忽略/覆盖为 `true`——不管你传什么，都是 true。
- `options` 会被存成内部快照（`handlers` 里的 plain object/array 字段会做递归快照）。
- 后续增量复用会比较内部的 options fingerprint（看的是 parser 的有效行为：syntax/forms/handler 函数身份）。
- 所以你每次传一个新的 `options` 对象进来，只要行为等价，就不会触发全量回退。
- 只要在 `applyEdit(...)` 里传了 `options`，会话会捕获并继承这次传入的快照。

推荐分层：

1. 默认：直接 `createIncrementalSession(...)`，让 session 接管快照生命周期。
2. low-level：只有你明确要把初始快照作为独立数据对象使用时，再手动调 `parseIncremental(...)`。

## 版本差异（增量 API）

| 版本      | 变化点                                                                                                                                    | 接入影响                                                  |
|---------|----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| `1.2.0` | 首次引入 `parseIncremental` 与 low-level 更新辅助能力                                                                                             | 增量 structural 缓存能力首次可用                                |
| `1.2.1` | 新增 `createIncrementalSession(...)` 与 auto 自适应策略（`mode`/`fallbackReason`）                                                               | 推荐从"手动 low-level"切到"session-first"                    |
| `1.2.2` | 新增右侧复用 seam probe、安全指纹校验、内部全量重建统计路径                                                                                                    | 内部正确性更稳但可能更保守                                         |
| `1.2.3` | 移除 low-level updater 公开导出，精简 session-only 类型，options 指纹改为内部状态                                                                          | 公共接入改为 session-first，调用方靠返回值推导类型                      |
| `1.2.4` | 右侧 zone 复用改为惰性 delta 平移（O(1) per zone）；快照克隆引入 frozen 快路径；签名哈希改为有界采样（头尾各 32 字符）；纯 inline 文档 zone 切分（`softZoneNodeCap`）；低 zone 守卫；内部重构压缩 | 头部编辑性能大幅改善；纯 inline 文档增量可用；新增可选会话选项 `softZoneNodeCap` |
| `1.2.5` | `cloneParseOptions` 延后到增量路径确认后执行；全量重建 fallback 复用已构建的 position tracker；`findDirtyRange` 改为单遍扫描（overlap 检测与插入点搜索合并）                     | full rebuild 路径常数开销减少（省一次 clone + 一次 tracker 构建）      |
| `1.3.8` | 新增 `applyEditWithDiff(...)`；顶层 diff 支持多段稳定岛；内部加入路径感知 `ops`；公开导出面只保留结果类型                                                                | 调用方可以直接消费结构化 diff，不必手写树比较；细粒度 diff 片段类型改为从结果字段推导      |

如果你手上有旧文档或历史示例，先确认本地装的版本再套用代码，免得对不上。

## `createIncrementalSession` 语义细节

`createIncrementalSession(...)` 返回的其实是一个基于闭包的状态容器。内部维护着一份可变的 `currentDoc`，对外暴露四个方法：

- `getDocument()`：拿当前快照
- `applyEdit(edit, newSource, options?)`：应用一次编辑，推进内部快照
- `applyEditWithDiff(edit, newSource, options?)`：应用一次编辑并推进，同时返回结构化 `diff`
- `rebuild(newSource, options?)`：强制全量重建，替换内部快照

换句话说，你不需要自己在每次编辑之间手动传递 `doc`——session 帮你管着呢。

### 策略行为

- `strategy: "incremental-only"`：
    - 优先走底层增量更新
    - 仅在底层更新失败时回退全量
- `strategy: "full-only"`：
    - 始终全量重建
    - `fallbackReason` 固定为 `FULL_ONLY_STRATEGY`
- `strategy: "auto"`（默认）：
    - 大编辑会直接全量
    - 可能进入临时"全量优先"冷却窗口
    - 非冷却期优先尝试增量

### `applyEdit` 决策流程图

上半部分是 session 层的策略门控，下半部分是内部增量更新的实际工作流。

```mermaid
flowchart TD
    A["applyEdit(edit, newSource)"] --> B{strategy?}
    B -->|full - only| C["全量重建"]
    C --> C1["✗ full-fallback · FULL_ONLY_STRATEGY"]
    B -->|auto / incremental - only| D{"auto 且<br/>editRatio > 阈值?"}
    D -->|是| E["全量重建"]
    E --> E1["✗ full-fallback · AUTO_LARGE_EDIT"]
    D -->|否| F{"auto 且<br/>处于冷却窗口?"}
    F -->|是| G["全量重建"]
    G --> G1["✗ full-fallback · AUTO_COOLDOWN"]
    F -->|否| H["进入内部增量路径 ↓"]
    H --> V{"edit 范围<br/>校验通过?"}
    V -->|否| V1["✗ full-fallback · 校验错误码"]
    V -->|是| FP{"options 指纹<br/>兼容?"}
    FP -->|否| FP1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    FP -->|是| ZE{"zone 列表<br/>非空?"}
    ZE -->|否| ZE1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    ZE -->|是| ZL{"zone 数量<br/>> 1?"}
    ZL -->|否| ZL1["✗ full-fallback · INTERNAL_FULL_REBUILD<br/>（低 zone 守卫）"]
    ZL -->|是| TG{"尾部覆盖<br/>安全?"}
    TG -->|否| TG1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    TG -->|是| DZ["定位脏区 zone 范围"]
    DZ --> RP["重解析脏窗口<br/>+ 右边界稳定扩展"]
    RP --> BG{"扩展字节<br/>超预算?"}
    BG -->|是| BG1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    BG -->|否| RZ{"有右侧<br/>zone 待复用?"}
    RZ -->|否| AS
    RZ -->|是| SP{"右接缝<br/>seam probe<br/>通过?"}
    SP -->|否| SP1["✗ full-fallback · INTERNAL_FULL_REBUILD"]
    SP -->|是| AS["拼接：左侧原样 +<br/>重解析结果 +<br/>右侧惰性 delta 平移"]
    AS --> OK["✓ incremental"]
```

### Auto 策略默认值

| 选项                            | 默认值    | 作用                                                       |
|-------------------------------|--------|----------------------------------------------------------|
| `maxEditRatioForIncremental`  | `0.2`  | 若 `max(替换长度, 插入长度) / 旧文档长度` 超过阈值，直接全量（`AUTO_LARGE_EDIT`） |
| `sampleWindowSize`            | `24`   | 自适应统计的滑动窗口大小                                             |
| `minSamplesForAdaptation`     | `6`    | 启动自适应判断所需最小样本数                                           |
| `maxFallbackRate`             | `0.35` | 窗口内回退率超过阈值时，切入全量优先冷却                                     |
| `switchToFullMultiplier`      | `1.1`  | 若"增量平均耗时 > 全量平均耗时 * 倍率"，切入全量优先冷却                         |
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

增量更新在受保护路径上，有时候会改走全量 `parseIncremental(...)`——比如 seam probe 拒绝了、options fingerprint
对不上、快照状态异常、或者扩展预算爆了。

碰到这种情况，`session.applyEdit(...)` 会返回 `mode: "full-fallback"`，附带 `fallbackReason: "INTERNAL_FULL_REBUILD"`
。这样你的外部监控和 benchmark 就能和真实执行路径对上号。

## 结果处理（会话 API）

`session.applyEdit(...)` 默认不抛异常——它总是返回一个结构化的结果对象。

```ts
const result = session.applyEdit(edit, newSource);
if (result.mode === "full-fallback") {
    console.log(result.fallbackReason);
}
```

常见的 `fallbackReason`：

- `INVALID_EDIT_RANGE`：offsets 对旧文本非法（负数、反向、越界）。
- `NEW_SOURCE_LENGTH_MISMATCH`：`newSource.length` 和 edit delta 对不上。
- `EDIT_TEXT_MISMATCH`：`edit.newText` 和 `newSource` 在 `startOffset` 处的切片不一致。
- `UNKNOWN`：非预期异常（多半是实现 bug 或外部异常）。
- `AUTO_LARGE_EDIT`：`auto` 策略觉得这次编辑改的太多了，直接全量。
- `AUTO_COOLDOWN`：`auto` 策略暂时进入全量偏好的冷却窗口。
- `FULL_ONLY_STRATEGY`：你自己设了 `strategy: "full-only"`，那就永远全量。
- `INTERNAL_FULL_REBUILD`：增量保护路径里面发现不对劲，主动升级成了全量重建。

## 多段编辑（IME / 格式化 / 协作合并）

增量接口设计上是"一次调用对应一个 edit"。如果编辑器一次提交了多段 patch，常见的做法有两种：

1. 按编辑器的应用顺序逐个调用 `session.applyEdit(...)`，每步都传对应的 `newSource`。
2. 在编辑器层把多段 patch 合并成一个大的 `(startOffset, oldEndOffset, newText)`，然后只调一次。

建议优先选 1——出了问题定位起来容易得多，哪一步开始对不上一眼就能看出来。

如果你的 UI 会缓存 diff 结果用于展示，尽量避免“按帧合并后只保留最后一条”的覆盖策略。同一帧里如果连发多次编辑，后一次
`isNoop: true` 可能把前一次有意义的 diff 覆盖掉，表现成“diff 像是随机消失”。

## 与 `parseSlice`（token-walker）配合

最典型的增量管线是这样的——"结构缓存负责定位，token-walker 负责局部 token 化"：

1. 用 `session.applyEdit(...)` 维护最新的 `doc.tree` / `doc.zones`。
2. 用结构查询（比如 `yume-dsl-token-walker` 的 `nodeAtOffset` / `enclosingNode`）找到"应该重算 tokens 的范围"。
3. 调 `parseSlice(fullText, node.position, dsl, tracker)` 只把那个范围重新解析成 `TextToken[]`，再拿去渲染或做更细粒度的
   lint。

这条链路能跑通的关键是：`doc.tree` 的 `position` 一定回指整篇 `newSource`（因为增量内部强制开了 trackPositions）。

## 性能建议（怎么用才快）

从 1.2.4 开始，右侧 zone 复用改成了**惰性 delta 平移**：每个 zone 只做 O(1) 的偏移量累积，节点位置要等到你真正去读
`doc.tree` 或 `doc.zones[i].nodes` 时才物化。连续多次头部编辑的话，delta 会自动叠加，不触发任何中间物化。

这意味着什么呢：

- **头部编辑不再是性能黑洞。** 以前每次编辑都要深拷贝整个右侧子树，现在只记一个数字就完事了。
- **中部/尾部编辑和以前一样快**——脏区本来就很小，没什么可优化的。
- 唯一要"付账"的时刻是你实际遍历 `doc.tree` 做渲染/导出时——那时候会一次性把攒着的 delta 应用到节点位置上。

几条实战建议：

- 文档很大且编辑频率高：用 session，让惰性平移帮你攒着，等到渲染帧再去读 `doc.tree`。
- 文档很大但只需要局部 token：组合 `parseSlice(...)` 往往收益最大——结构缓存定位，token-walker 局部重解析。
- 把 options 当作不可变配置：`parseIncremental` 会把 options 做快照存进 `doc.parseOptions`（handlers 里 plain object/array
  字段会递归克隆），这样调用方后续 mutate options 也不会造成幽灵行为。
- 保持 `handlers` 引用稳定：增量复用靠 options fingerprint 判断兼容性，handler 函数引用不变 = fingerprint 不变 = 不会触发全量。

## Zone 切分与实测性能（1.2.4+）

增量解析的收益取决于 zone 数量——zone 越多，单次编辑需要重解析的窗口越小，可复用的左/右 zone 越多。

### 问题：纯 inline 文档只有 1 个 zone

在 1.2.4 之前，`buildZones(...)` 的切分规则是：只有 `raw` 和 `block` 节点才是 zone 边界。如果你的文档全是 text / escape /
separator / inline（没有任何 `$$tag()%...%end$$` 或 `$$tag()*\n...\n*end$$`），整个文档只会产出 **1 个 zone**。

1 个 zone 意味着增量路径的"脏区"就是整篇文档——跟全量重建一样，还多了签名比对、seam probe 等开销。低 zone 守卫（见下文）会在
zone ≤ 1 时直接跳到全量重建，避免白白浪费。

### 解决方案：软节点上限切分

1.2.4 的增量路径内部引入了 `buildZonesInternal(nodes, softNodeCap)`：当连续非 breaker 节点累积到 `softNodeCap`（默认
64）时，自动在节点 `endOffset` 处切分出新 zone。

- 切分点始终落在节点边界上 → 合法的解析重入点
- 不影响 seam probe 不变量（probe 仍然比较签名，不关心切分原因）
- 公开 API `buildZones(...)` **不受影响**——它内部传 `softNodeCap = Infinity`，行为与 1.2.x 完全一致

你可以通过 `IncrementalSessionOptions.softZoneNodeCap` 调节这个值：

```ts
const session = createIncrementalSession(source, {handlers}, {
    softZoneNodeCap: 128,  // 更大的 zone → 更少的签名比对开销，但脏窗更宽
});
```

### 低 zone 守卫

当上一快照的 zone 数量 ≤ 1 时（典型场景：极短文档或无 handler 的纯文本），增量路径直接跳到全量重建。原因很简单：1 个 zone
没有任何左/右可复用结构，增量路径的全部开销（签名、probe、delta）都是浪费。

这个守卫在流程图里对应 "zone 数量 > 1?" 节点。触发时返回 `INTERNAL_FULL_REBUILD`。

### 什么场景收益最大

```text
场景                           zone 数    增量收益
──────────────────────────────────────────────────────────
纯 inline + zone 切分           ~264      ★★★★★  ~10×
中等 raw/block 密度              ~3700     ★★★★   ~9×
密集 raw/block                  ~17000+   ★★     ~3.5×
短文档（< 几百字符）              ≤ 1       ☆      走全量更快
无 handler 纯文本                1         ☆      走全量更快
```

zone 不是越多越好——每个 zone 都有签名计算、assembly 拼接、delta shift 的固定常数开销。实测表明几百到几千 zone 是甜区，超过万级后
zone 开销反而占主导。

经验法则：**只要文档长到全量重建开始让你感觉到延迟（比如 > 10 ms），zone 切分就能把增量拉到可用范围。**

### 实测数据（1 MB 文档，鲲鹏 920 aarch64，Node v24.14.0）

| 场景                         | zone 数 | 增量 median | 全量      | 加速比       | GC 稳定性                   |
|----------------------------|--------|-----------|---------|-----------|--------------------------|
| 纯 inline（softCap=64）       | 264    | ~12 ms    | ~127 ms | **~10×**  | 50 次连续编辑无退化，median ~9 ms |
| 稀疏 raw（每 50 行 1 个 breaker） | 1571   | ~12 ms    | ~130 ms | **~10×**  | —                        |
| 中等 raw（每 20 行 1 个 breaker） | 3757   | ~15 ms    | ~130 ms | **~9×**   | —                        |
| 密集 raw（每 10 行 1 个 breaker） | 7015   | ~19 ms    | ~130 ms | **~7×**   | —                        |
| 超密集 raw（每 3 行 1 个 breaker） | 17871  | ~38 ms    | ~136 ms | **~3.5×** | —                        |

> 测试环境与[性能](zh-CN-性能)页同机同口径。编辑位置固定在头部区域（最坏方向：右侧 zone 最多），单字符替换。

### Mermaid：zone 切分决策

```mermaid
flowchart TD
    N["顶层节点序列"] --> IS{"节点是<br/>raw / block?"}
    IS -->|是| FH["flush 已累积软 zone"]
    FH --> HB["硬边界：独占 zone"]
    HB --> IS
    IS -->|否| ACC["累积到当前软 zone"]
    ACC --> CAP{"累积节点数<br/>≥ softNodeCap?"}
    CAP -->|是| FS["flush 当前软 zone"]
    FS --> IS
    CAP -->|否| IS
```

## 常见坑（踩一次就会记住）

- `oldEndOffset` 是 exclusive 的，不是 inclusive。这个看起来小，但 off-by-one 的 bug 真出了挺难查的。
- offsets 都是 JavaScript 字符串 offset（UTF-16 code units），不是"字符数 / rune count"。碰到 emoji 或 CJK 扩展字符时这个区别就出来了。
- `edit.newText` 必须和 `newSource` 对得上。你传了"长度对了但内容不是这个 edit 的"进去，会直接被 `EDIT_TEXT_MISMATCH`
  拦住——别问我怎么知道的。
- raw/block 语法依赖真实换行：如果你在测试里写 `"\\n"`（反斜杠+n）而不是 `"\n"`，解析行为会完全不一样。这个坑在写单测的时候特别容易踩。

## 边界规则（内部 updater）

增量更新不是"随便选个窗口重算一下"——它是按 `Zone[]` 做边界稳定的。理解下面这些规则能帮你弄清楚增量更新到底在干什么，以及为什么某些情况下它会选择回退全量。

1. **初始脏区（zone 级）：**
    - `findDirtyRange` 用单遍线性扫描同时完成 overlap 检测和插入点定位（1.2.5 起合并为一次遍历，不再分两遍）。
    - 如果 edit 和已有 zone 有交集：初始脏区范围是"相交区间 + 左边 1 个 zone + 右边 1 个 zone"。多扩一个 zone
      是为了确保编辑边界处的上下文不丢失——结构语法可能跨 zone 产生影响。
    - 如果 edit 是纯插入且没有和任何 zone 相交：初始范围取插入点两侧的相邻 zone。道理一样，要保证插入点附近的结构上下文完整。
2. **右边界稳定扩展：**
    - 重解析当前脏区之后，如果"重解析末端 offset"和"当前脏区右端 offset"不一致，说明结构还没稳定下来，就继续向右扩 1 个
      zone。
    - 一直扩到右边界稳定为止，或者到了文档末尾。这一步的意义是：结构变化可能像波纹一样往右扩散，必须追到它收敛为止。
3. **右接缝 seam probe 复用校验：**
    - 右侧 zone 要复用，必须先过 seam probe：在拼接边界重新解析一小段，把产出的 zone 签名和旧的右侧 zone 签名做比较。
    - 签名用的是有界采样哈希（头尾各 32 字符），O(1) 就能完成单节点比对，同时能检出绝大多数"长度相同但内容不同"的情况。
    - 如果 probe 没过，就直接回退全量——宁可慢一次也不要拼出一棵错误的树。
4. **扩展预算保护：**
    - 右扩过程中有一个累计重解析字节预算（`2 × newSource.length`）。超过这个阈值就自动回退全量 `parseIncremental(...)`
      。这是为了防止某些极端情况下反复扩窗把性能打穿。
5. **右侧惰性 delta 平移（1.2.4+）：**
    - 通过 seam probe 的右侧 zone 不再做深拷贝 + 递归位置平移了。
    - 每个 zone 只记一个 `pendingDelta`（偏移量差值），节点位置到消费时才物化。
    - 连续多次编辑的 delta 会自动叠加，不会触发中间物化——所以连续敲字时右侧几乎零开销。
6. **快照异常回退：**
    - 如果输入快照本身就有问题（比如 `zones` 为空、尾部 coverage 异常），直接回退全量重建。不试了，起点就不对。
7. **全量回退路径的常数优化（1.2.5+）：**
    - `cloneParseOptions` 延后到增量路径确认后才执行。指纹不匹配、低 zone 守卫、尾部 gap 等早期守卫触发的全量重建不再多做一次无用的
      options 克隆。
    - 增量路径已经构建的 `positionTracker` 在 fallback 全量重建时直接复用，不再重新构建。

日常使用就记住一点：公共接入默认用 `createIncrementalSession(...)` 就对了。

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
    IncrementalSessionApplyResult,
    IncrementalSessionApplyWithDiffResult,
    IncrementalSessionOptions,
    TokenDiffResult,
} from "yume-dsl-rich-text";
```

## 类型速查（字段级）

增量类型的公开导出面刻意保持小而稳。session 相关类型建议直接从 `createIncrementalSession(...)` 的返回值让 TypeScript
推导出来；diff 的细粒度片段类型也**故意不从 root 单独导出**，避免把每个内部拆分件都变成长期兼容负担。稳定主契约是
`TokenDiffResult`，需要更细类型时再从字段派生即可。

```ts
type DiffPatch = TokenDiffResult["patches"][number];
type DiffRange = TokenDiffResult["unchangedRanges"][number];
type DiffOp = TokenDiffResult["ops"][number];
```

实际项目里，`createIncrementalSession(...)` 返回值的类型几乎总能被 TypeScript 自动推导，不需要你额外声明什么 session 类型。

下面还是会把每个字段的语义列出来，方便你阅读和对照实现。

### `IncrementalEdit`

描述的是针对上一次快照文本（`doc.source`）的一次编辑：

```ts
export interface IncrementalEdit {
    startOffset: number;
    oldEndOffset: number; // exclusive，基于旧文本 offsets
    newText: string;
}
```

这里有个细节容易踩坑：

- `startOffset` / `oldEndOffset` 是基于旧文本（`session.getDocument().source`）的 offset。
- `newText` 必须与 `newSource.slice(startOffset, startOffset + newText.length)` 一致，否则会触发回退原因
  `EDIT_TEXT_MISMATCH`。

### `IncrementalDocument`

这是结构缓存的快照：

```ts
export interface IncrementalDocument {
    source: string;
    zones: Zone[];
    tree: StructuralNode[];
    parseOptions?: IncrementalParseOptions;
}
```

每个字段的含义：

- `source`：快照对应的整篇文本。
- `tree`：顶层 `StructuralNode[]`（增量路径内部强制 `trackPositions: true`）。
- `zones`：由 `buildZones(tree)` 得到的 `Zone[]`（按顶层节点做连续分组）。
- `parseOptions`：传入 options 的内部快照（用于跨 edit 继承和兼容性判断）。
- options 兼容性的 fingerprint 由内部状态维护，不在公开字段里。

### `IncrementalParseOptions`

`parseIncremental(...)` / `createIncrementalSession(...)` / `session.applyEdit(...)` 接受的 options 类型：

```ts
export type IncrementalParseOptions = Omit<
    StructuralParseOptions,
    "trackPositions" | "baseOffset" | "tracker"
>;
```

几个要点：

- `trackPositions` 在增量路径会被内部强制开启——你在这里关不掉。
- `baseOffset` / `tracker` 是增量切片更新的内部参数，不需要调用方传。
- 尽量保持 `handlers` 引用稳定，这样能提升增量复用的命中率。

### 会话对象

`createIncrementalSession(...)` 返回一个 correctness-first 的会话对象，内部维护当前快照，提供四个方法：

- `getDocument(): IncrementalDocument`：读取当前快照。
- `applyEdit(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)`：应用一次编辑并推进快照。
- `applyEditWithDiff(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)`：应用一次编辑并推进快照，同时返回 `diff`。
- `rebuild(newSource: string, options?: IncrementalParseOptions): IncrementalDocument`：强制全量重建并替换快照。

补充说明：

- `applyEdit(...)` 默认不抛异常，返回结构化结果（`doc`、`mode`、可选 `fallbackReason`）。
- `rebuild(...)` 会执行全量 `parseIncremental(...)` 并替换当前快照。

### `applyEdit` 的 `mode` 取值

`result.mode` 是一个字符串，两种可能：

- `"incremental"`：这次走增量路径成功了。
- `"full-fallback"`：这次直接基于 `newSource` 全量重建了。

### `strategy` 取值

`sessionOptions.strategy` 是一个字符串：

- `"auto"`：自适应策略（可能因为大编辑或冷却窗口而直接全量）。
- `"incremental-only"`：优先尝试增量，失败了才全量回退。
- `"full-only"`：始终全量重建。

### `fallbackReason` 取值

`result.fallbackReason` 仅当 `mode === "full-fallback"` 时才存在。

常见取值：

- `INVALID_EDIT_RANGE`：offsets 对旧 `doc.source` 非法（负数、反向、越界）。
- `NEW_SOURCE_LENGTH_MISMATCH`：`newSource.length` 和 edit delta 对不上。
- `EDIT_TEXT_MISMATCH`：`edit.newText` 和 `newSource` 在 `startOffset` 处切片不一致。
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
    softZoneNodeCap?: number;
}
```

这些参数主要影响 `"auto"` 的自适应行为，默认值和具体效果见上文的表格。

`softZoneNodeCap` 控制增量内部 zone 构建的软切分上限——连续非 breaker 节点超过此数量时自动切分成多个 zone。默认值 `64`。对于纯
inline 文档，这个参数决定了 zone 粒度，直接影响增量复用率。最小有效值 2（内部 clamp）。

### `applyEdit` 返回字段

`applyEdit(...)` 返回一个对象，包含：

- `doc`：调用后最新的快照。
- `mode`：`"incremental"` 或 `"full-fallback"`。
- `fallbackReason`：仅当 `mode === "full-fallback"` 时存在。

### `applyEditWithDiff` 返回字段

`applyEditWithDiff(...)` 返回 `IncrementalSessionApplyWithDiffResult`，展开后就是：

- `doc` / `mode` / `fallbackReason`：和 `applyEdit(...)` 一样。
- `diff: TokenDiffResult`：这次编辑对应的结构化 diff。

`TokenDiffResult` 的字段语义：

- `isNoop`：这次编辑是否没有产生结构 token 变化（`patches` 和 `ops` 都为空）。
- `patches`：顶层 token-index patch 列表，可能有多段。
- `unchangedRanges`：顶层未变化区间，对应稳定岛。
- `ops`：路径感知结构化操作。调用方通常只需要按 `kind` 分派即可；真要拿元素类型，优先写
  `TokenDiffResult["ops"][number]`，而不是依赖 root 入口的细粒度命名导出。
- `dirtySpanOld` / `dirtySpanNew`：旧/新源码坐标系下的脏区间。
