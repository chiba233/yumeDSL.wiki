# 增量解析

[性能](zh-CN-性能) | [API 参考](zh-CN-API-参考) | [源码位置追踪](zh-CN-源码位置追踪)

`parseStructural(...)` 已经很快，但在编辑器场景里，每敲一个键就跑一遍全量 structural 扫描——这开销你肯定不想要。这一页聊的就是 `yume-dsl-rich-text` 提供的"增量 structural 缓存"API，帮你省掉那些没必要的重复计算。

> 🚨🚨 **这是实验性 API，随时可能改！** 🚨🚨
>
> `createIncrementalSession(...)` / `parseIncremental(...)`
> 还在快速迭代中，小版本之间签名、行为、策略都可能变。
>
> **接入生产之前，你必须保留一条"随时可以全量重建"的兜底路径，并且真的验证过它能跑通。** 别赌增量路径永远不出问题。

增量 API 帮你维护两样东西：

- `tree`：强制开启 `trackPositions: true` 的 `StructuralNode[]`
- `zones`：由 `buildZones(tree)` 得到的 `Zone[]`

它跟 tree-sitter 那种节点级复用不是一回事。我们的核心思路是"把脏区重新解析一遍，没碰到的 zone 直接复用"。

## 什么时候用

- 文档比较大（几十 KB 往上），而且你在编辑器里需要按键级别反复跑 structural parse。
- 你想维护一份稳定的 `StructuralNode[]` + `Zone[]` 缓存，拿来驱动高亮、outline、lint、增量管线之类的。
- 你想把 structural 缓存和 `yume-dsl-token-walker` 的 `parseSlice(...)` 组合起来，实现"只重新解析被编辑区域"的 `TextToken[]` 生成。

如果你已经能定位到需要重解析的区域，而且只需要做 substring parse，那单用 `parseSlice(...)` 往往就够了，不用搬出整套增量机制。

---

## 快速开始（编辑器接入）

**推荐做法：** 用 `createIncrementalSession(...)` 创建一个会话，之后每次编辑调 `session.applyEdit(...)`。它会在保证语义正确的前提下尽量走增量，实在不行就自动降级全量——你不用操心。

下面的例子假设你的编辑器已经能提供三元组 `(startOffset, oldEndOffset, newText)` 以及编辑后的完整 `newSource`：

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

## 最新版本（1.2.4）直接可用写法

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

## API 一览

```ts
import {
    createIncrementalSession,
    parseIncremental,
} from "yume-dsl-rich-text";
```

### 当前版本（1.2.4）精确签名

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

有几个容易忽略的地方：

- `trackPositions` 在增量路径中会被**内部强制开启**——你不需要手动设，也关不掉。
- `edit.startOffset` / `edit.oldEndOffset` 是**旧文本 `doc.source`** 的 offset，而且 `oldEndOffset` 是 exclusive 的。
- `newSource` 必须是编辑后的整篇文本——这个 API 不会帮你把 edit 应用上去。
- `sessionOptions.strategy` 支持 `"auto"`（默认）、`"incremental-only"`、`"full-only"`。

## `parseIncremental(...)` 契约（你可以依赖什么）

`parseIncremental(source, options?)` 是整个增量流程的起点——你可以把它理解成"初始快照构建器"。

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

推荐的用法：

1. 首次加载文档时调一次 `parseIncremental(...)`。
2. 把返回的 `doc` 当作结构缓存的基线。
3. 后续每次编辑通过 `createIncrementalSession(...).applyEdit(...)` 安全地推进缓存。

## 版本差异（增量 API）

| 版本      | 变化点                                                                          | 接入影响                                    |
|---------|------------------------------------------------------------------------------|-----------------------------------------|
| `1.2.0` | 首次引入 `parseIncremental` 与 low-level 更新辅助能力                               | 增量 structural 缓存能力首次可用                    |
| `1.2.1` | 新增 `createIncrementalSession(...)` 与 auto 自适应策略（`mode`/`fallbackReason`）     | 推荐从"手动 low-level"切到"session-first"      |
| `1.2.2` | 新增右侧复用 seam probe、安全指纹校验、内部全量重建统计路径                                          | 内部正确性更稳但可能更保守                         |
| `1.2.3` | 移除 low-level updater 公开导出，精简 session-only 类型，options 指纹改为内部状态 | 公共接入改为 session-first，调用方靠返回值推导类型 |
| `1.2.4` | 右侧 zone 复用改为惰性 delta 平移（O(1) per zone）；快照克隆引入 frozen 快路径；签名哈希改为有界采样（头尾各 32 字符）；纯 inline 文档 zone 切分（`softZoneNodeCap`）；低 zone 守卫；内部重构压缩 | 头部编辑性能大幅改善；纯 inline 文档增量可用；新增可选会话选项 `softZoneNodeCap` |
| `1.2.5` | `cloneParseOptions` 延后到增量路径确认后执行；全量重建 fallback 复用已构建的 position tracker；`findDirtyRange` 改为单遍扫描（overlap 检测与插入点搜索合并） | full rebuild 路径常数开销减少（省一次 clone + 一次 tracker 构建） |

如果你手上有旧文档或历史示例，先确认本地装的版本再套用代码，免得对不上。

## `createIncrementalSession` 语义细节

`createIncrementalSession(...)` 返回的其实是一个基于闭包的状态容器。内部维护着一份可变的 `currentDoc`，对外暴露三个方法：

- `getDocument()`：拿当前快照
- `applyEdit(edit, newSource, options?)`：应用一次编辑，推进内部快照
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

    B -->|full-only| C["全量重建"]
    C --> C1["✗ full-fallback · FULL_ONLY_STRATEGY"]

    B -->|auto / incremental-only| D{"auto 且<br/>editRatio > 阈值?"}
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

增量更新在受保护路径上，有时候会改走全量 `parseIncremental(...)`——比如 seam probe 拒绝了、options fingerprint 对不上、快照状态异常、或者扩展预算爆了。

碰到这种情况，`session.applyEdit(...)` 会返回 `mode: "full-fallback"`，附带 `fallbackReason: "INTERNAL_FULL_REBUILD"`。这样你的外部监控和 benchmark 就能和真实执行路径对上号。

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

## 与 `parseSlice`（token-walker）配合

最典型的增量管线是这样的——"结构缓存负责定位，token-walker 负责局部 token 化"：

1. 用 `session.applyEdit(...)` 维护最新的 `doc.tree` / `doc.zones`。
2. 用结构查询（比如 `yume-dsl-token-walker` 的 `nodeAtOffset` / `enclosingNode`）找到"应该重算 tokens 的范围"。
3. 调 `parseSlice(fullText, node.position, dsl, tracker)` 只把那个范围重新解析成 `TextToken[]`，再拿去渲染或做更细粒度的 lint。

这条链路能跑通的关键是：`doc.tree` 的 `position` 一定回指整篇 `newSource`（因为增量内部强制开了 trackPositions）。

## 性能建议（怎么用才快）

从 1.2.4 开始，右侧 zone 复用改成了**惰性 delta 平移**：每个 zone 只做 O(1) 的偏移量累积，节点位置要等到你真正去读 `doc.tree` 或 `doc.zones[i].nodes` 时才物化。连续多次头部编辑的话，delta 会自动叠加，不触发任何中间物化。

这意味着什么呢：

- **头部编辑不再是性能黑洞。** 以前每次编辑都要深拷贝整个右侧子树，现在只记一个数字就完事了。
- **中部/尾部编辑和以前一样快**——脏区本来就很小，没什么可优化的。
- 唯一要"付账"的时刻是你实际遍历 `doc.tree` 做渲染/导出时——那时候会一次性把攒着的 delta 应用到节点位置上。

几条实战建议：

- 文档很大且编辑频率高：用 session，让惰性平移帮你攒着，等到渲染帧再去读 `doc.tree`。
- 文档很大但只需要局部 token：组合 `parseSlice(...)` 往往收益最大——结构缓存定位，token-walker 局部重解析。
- 把 options 当作不可变配置：`parseIncremental` 会把 options 做快照存进 `doc.parseOptions`（handlers 里 plain object/array 字段会递归克隆），这样调用方后续 mutate options 也不会造成幽灵行为。
- 保持 `handlers` 引用稳定：增量复用靠 options fingerprint 判断兼容性，handler 函数引用不变 = fingerprint 不变 = 不会触发全量。

## Zone 切分与实测性能（1.2.4+）

增量解析的收益取决于 zone 数量——zone 越多，单次编辑需要重解析的窗口越小，可复用的左/右 zone 越多。

### 问题：纯 inline 文档只有 1 个 zone

在 1.2.4 之前，`buildZones(...)` 的切分规则是：只有 `raw` 和 `block` 节点才是 zone 边界。如果你的文档全是 text / escape / separator / inline（没有任何 `$$tag()%...%end$$` 或 `$$tag()*\n...\n*end$$`），整个文档只会产出 **1 个 zone**。

1 个 zone 意味着增量路径的"脏区"就是整篇文档——跟全量重建一样，还多了签名比对、seam probe 等开销。低 zone 守卫（见下文）会在 zone ≤ 1 时直接跳到全量重建，避免白白浪费。

### 解决方案：软节点上限切分

1.2.4 的增量路径内部引入了 `buildZonesInternal(nodes, softNodeCap)`：当连续非 breaker 节点累积到 `softNodeCap`（默认 64）时，自动在节点 `endOffset` 处切分出新 zone。

- 切分点始终落在节点边界上 → 合法的解析重入点
- 不影响 seam probe 不变量（probe 仍然比较签名，不关心切分原因）
- 公开 API `buildZones(...)` **不受影响**——它内部传 `softNodeCap = Infinity`，行为与 1.2.x 完全一致

你可以通过 `IncrementalSessionOptions.softZoneNodeCap` 调节这个值：

```ts
const session = createIncrementalSession(source, { handlers }, {
  softZoneNodeCap: 128,  // 更大的 zone → 更少的签名比对开销，但脏窗更宽
});
```

### 低 zone 守卫

当上一快照的 zone 数量 ≤ 1 时（典型场景：极短文档或无 handler 的纯文本），增量路径直接跳到全量重建。原因很简单：1 个 zone 没有任何左/右可复用结构，增量路径的全部开销（签名、probe、delta）都是浪费。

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

zone 不是越多越好——每个 zone 都有签名计算、assembly 拼接、delta shift 的固定常数开销。实测表明几百到几千 zone 是甜区，超过万级后 zone 开销反而占主导。

经验法则：**只要文档长到全量重建开始让你感觉到延迟（比如 > 10 ms），zone 切分就能把增量拉到可用范围。**

### 实测数据（1 MB 文档，鲲鹏 920 aarch64，Node v24.14.0）

| 场景 | zone 数 | 增量 median | 全量 | 加速比 | GC 稳定性 |
|------|---------|-----------|------|--------|----------|
| 纯 inline（softCap=64） | 264 | ~12 ms | ~127 ms | **~10×** | 50 次连续编辑无退化，median ~9 ms |
| 稀疏 raw（每 50 行 1 个 breaker） | 1571 | ~12 ms | ~130 ms | **~10×** | — |
| 中等 raw（每 20 行 1 个 breaker） | 3757 | ~15 ms | ~130 ms | **~9×** | — |
| 密集 raw（每 10 行 1 个 breaker） | 7015 | ~19 ms | ~130 ms | **~7×** | — |
| 超密集 raw（每 3 行 1 个 breaker） | 17871 | ~38 ms | ~136 ms | **~3.5×** | — |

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
- `edit.newText` 必须和 `newSource` 对得上。你传了"长度对了但内容不是这个 edit 的"进去，会直接被 `EDIT_TEXT_MISMATCH` 拦住——别问我怎么知道的。
- raw/block 语法依赖真实换行：如果你在测试里写 `"\\n"`（反斜杠+n）而不是 `"\n"`，解析行为会完全不一样。这个坑在写单测的时候特别容易踩。

## 边界规则（内部 updater）

增量更新不是"随便选个窗口重算一下"——它是按 `Zone[]` 做边界稳定的。理解下面这些规则能帮你弄清楚增量更新到底在干什么，以及为什么某些情况下它会选择回退全量。

1. **初始脏区（zone 级）：**
    - `findDirtyRange` 用单遍线性扫描同时完成 overlap 检测和插入点定位（1.2.5 起合并为一次遍历，不再分两遍）。
    - 如果 edit 和已有 zone 有交集：初始脏区范围是"相交区间 + 左边 1 个 zone + 右边 1 个 zone"。多扩一个 zone 是为了确保编辑边界处的上下文不丢失——结构语法可能跨 zone 产生影响。
    - 如果 edit 是纯插入且没有和任何 zone 相交：初始范围取插入点两侧的相邻 zone。道理一样，要保证插入点附近的结构上下文完整。
2. **右边界稳定扩展：**
    - 重解析当前脏区之后，如果"重解析末端 offset"和"当前脏区右端 offset"不一致，说明结构还没稳定下来，就继续向右扩 1 个 zone。
    - 一直扩到右边界稳定为止，或者到了文档末尾。这一步的意义是：结构变化可能像波纹一样往右扩散，必须追到它收敛为止。
3. **右接缝 seam probe 复用校验：**
    - 右侧 zone 要复用，必须先过 seam probe：在拼接边界重新解析一小段，把产出的 zone 签名和旧的右侧 zone 签名做比较。
    - 签名用的是有界采样哈希（头尾各 32 字符），O(1) 就能完成单节点比对，同时能检出绝大多数"长度相同但内容不同"的情况。
    - 如果 probe 没过，就直接回退全量——宁可慢一次也不要拼出一棵错误的树。
4. **扩展预算保护：**
    - 右扩过程中有一个累计重解析字节预算（`2 × newSource.length`）。超过这个阈值就自动回退全量 `parseIncremental(...)`。这是为了防止某些极端情况下反复扩窗把性能打穿。
5. **右侧惰性 delta 平移（1.2.4+）：**
    - 通过 seam probe 的右侧 zone 不再做深拷贝 + 递归位置平移了。
    - 每个 zone 只记一个 `pendingDelta`（偏移量差值），节点位置到消费时才物化。
    - 连续多次编辑的 delta 会自动叠加，不会触发中间物化——所以连续敲字时右侧几乎零开销。
6. **快照异常回退：**
    - 如果输入快照本身就有问题（比如 `zones` 为空、尾部 coverage 异常），直接回退全量重建。不试了，起点就不对。
7. **全量回退路径的常数优化（1.2.5+）：**
    - `cloneParseOptions` 延后到增量路径确认后才执行。指纹不匹配、低 zone 守卫、尾部 gap 等早期守卫触发的全量重建不再多做一次无用的 options 克隆。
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
    IncrementalSessionOptions,
} from "yume-dsl-rich-text";
```

## 类型速查（字段级）

增量类型的公开导出面尽量做小。session 相关的类型，建议直接从 `createIncrementalSession(...)` 的返回值让 TypeScript 推导出来——既类型安全，又省得你手动 import 一堆类型名。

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
- `newText` 必须与 `newSource.slice(startOffset, startOffset + newText.length)` 一致，否则会触发回退原因 `EDIT_TEXT_MISMATCH`。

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

`createIncrementalSession(...)` 返回一个 correctness-first 的会话对象，内部维护当前快照，提供三个方法：

- `getDocument(): IncrementalDocument`：读取当前快照。
- `applyEdit(edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions)`：应用一次编辑并推进快照。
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

`softZoneNodeCap` 控制增量内部 zone 构建的软切分上限——连续非 breaker 节点超过此数量时自动切分成多个 zone。默认值 `64`。对于纯 inline 文档，这个参数决定了 zone 粒度，直接影响增量复用率。最小有效值 2（内部 clamp）。

### `applyEdit` 返回字段

`applyEdit(...)` 返回一个对象，包含：

- `doc`：调用后最新的快照。
- `mode`：`"incremental"` 或 `"full-fallback"`。
- `fallbackReason`：仅当 `mode === "full-fallback"` 时存在。
