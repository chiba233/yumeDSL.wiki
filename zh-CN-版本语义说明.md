# 版本语义说明

[增量解析](zh-CN-增量解析) | [线性时间复杂度](zh-CN-线性时间复杂度) | [首页](Home)

这一页专门收集 **“版本升级后，哪些公开语义或可观察行为发生了变化”**。

它不重复 API 全量说明；字段签名、使用方式、复杂度推导仍以各自主题页为准。这里关注的是：

- 升级时需要特别留意的行为差异
- 同一个 API 在不同版本里的契约变化
- 合法输入之外，错误恢复 / 降级策略上用户可观察到的差异

---

## Compatibility notes

这些属于“**升级时常被问到，但不一定只和增量解析相关**”的兼容性说明。具体 API 细节请直接看各自链接页面：

| 主题 | 自哪个版本开始 | 说明 |
|------|----------------|------|
| 同名标签同时支持 inline + block/raw | `1.0.7+` | 见 [DSL 语法](zh-CN-DSL-语法) / [编写标签处理器](zh-CN-编写标签处理器) |
| `createParser` 的 partial override 深合并 | `1.0.11+` | 见 [API 参考](zh-CN-API-参考) / [DslContext](zh-CN-DslContext) |
| `declareMultilineTags` 支持 inline form（`MultilineForm: "inline"`） | `1.0.14+` | 见 [处理器辅助函数](zh-CN-处理器辅助函数) |
| 隐式 inline shorthand `name(...)` | `1.3.0+` | 见 [DSL 语法](zh-CN-DSL-语法) / [错误处理](zh-CN-错误处理) |

---

## `onError` 版本语义（`1.1.x`）

这一组不是性能，而是兼容性补充。下面的结论基于同一套 fixture，对比
`parseRichText` / `stripRichText` / `parseStructural` 三个 API 在 `onError` 回调里收到的错误码序列。

| 行为组 | 版本 |
|-----|------|
| A   | `1.1.0`、`1.1.5` |
| B   | `1.1.1` |
| C   | `1.1.2`、`1.1.3`、`1.1.4` |

这说明 `1.1.x` 内部的 `onError` 语义并不是单调演进，而是至少出现过两次漂移。
后续兼容性判断现在统一以 `1.1.2` / `1.1.3` / `1.1.4` 这一组作为 `onError` 基准。

主要差异可以直接概括成三段：

- `1.1.0` 和 `1.1.5` 同组：在 `parseRichText` / `stripRichText` 上更容易把 block 退化路径报成
  `INLINE_NOT_CLOSED`；与此同时，在 `parseStructural` 上又会少报一批未闭合 / 恢复路径错误
- `1.1.1` 是单独一组：相比 `1.1.2` 到 `1.1.4`，它少报了
  `[Block/Unknown] 文本混入未知 block` 这一类 `BLOCK_CLOSE_MALFORMED`
- `1.1.2` / `1.1.3` / `1.1.4` 同组：这三版的 `onError` 语义一致，也是后续兼容性判断采用的基线

---

## 增量解析 / diff 版本时间线

| 版本 | 变化点 | 接入影响 |
|------|--------|----------|
| `1.2.0` | 首次引入 `parseIncremental` 与 low-level 更新辅助能力 | 增量 structural 缓存能力首次可用 |
| `1.2.1` | 新增 `createIncrementalSession(...)` 与 auto 自适应策略 | 推荐从手动 low-level 切到 session-first |
| `1.2.2` | 新增右侧复用 seam probe、安全指纹校验、内部全量重建统计路径 | 内部正确性更稳，但可能更保守 |
| `1.2.3` | 移除 low-level updater 公开导出，精简 session-only 类型 | 公共接入改为 session-first |
| `1.2.4` | 右侧 zone 惰性 delta 平移；签名有界采样；纯 inline zone 切分（`softZoneNodeCap`）；低 zone 守卫 | 头部编辑性能大幅改善；纯 inline 文档增量可用 |
| `1.2.5` | `cloneParseOptions` 延后；全量重建复用 position tracker；`findDirtyRange` 单遍扫描 | full rebuild 路径常数开销减少 |
| `1.3.8` | 新增 `applyEditWithDiff(...)`；顶层 diff 支持多段稳定岛；内部加入路径感知 `ops` | 调用方可以直接消费结构化 diff |
| `1.3.9` | `TokenDiffResult` 新增 `isNoop`；保守 diff 的空树 no-op 语义明确 | 调用方可以明确区分“发生编辑但结构未变”和“普通非空 diff” |
| `1.4.0` | 增量接入面按 stable 合约描述；session 回退语义与 diff 预期按稳定版本面说明；默认 session diff 带硬预算与局部 dirty-window 细化 | `1.3.x` 集成可直接升级到 `1.4.x`，但应按稳定契约理解 session-first 行为；默认 worst-case 会更早粗化 |
| `1.4.1` | 深层未闭合 inline 的增量编辑不再落入极慢 EOF 恢复路径；full parse / dirty-window reparse / seam probe 的 EOF 恢复语义统一 | 编辑器场景下删除大量尾部 `)$$` 不再容易卡住；整文档路径与增量路径的恢复行为保持一致 |

---

## 公开类型面变化

这一节专门记录“**运行时行为可能没变，但 TypeScript 可见类型变了**”的升级注意点。

### `1.3.0`：shorthand 相关公开类型进入接入面

从 `1.3.0` 起，公开类型面新增了 shorthand 相关入口：

```ts
type InlineShorthandOption = boolean | readonly string[];

interface ParseOptions {
    implicitInlineShorthand?: InlineShorthandOption;
}
```

同时 structural 节点也会显式标记 shorthand 来源：

```ts
interface InlineNode {
    implicitInlineShorthand?: boolean;
}
```

### 接入影响

- `name(...)` 不再只是“解析器内部行为”，而是进入了调用方可配置、可观察的公开类型面
- 如果你会消费 `StructuralNode`，升级到 `1.3+` 后需要接受 inline 节点上可能出现 `implicitInlineShorthand: true`
- 如果你自己包装 `ParseOptions` 类型，也要把 `implicitInlineShorthand` 纳入

### `1.3.0`：shorthand 专属错误码进入公开错误类型

从 `1.3.0` 起，公开错误码集合里新增：

```ts
type ErrorCode =
    | "SHORTHAND_NOT_CLOSED"
    | /* ...existing codes */;
```

它的语义是：

- 只针对隐式 inline shorthand（`name(...)`）未闭合
- 不替代完整 inline form 的 `INLINE_NOT_CLOSED`
- 也就是说，`name(unclosed` 与 `$$name(unclosed` 在 `onError` 里现在是**不同错误码**

如果你的上层会：

- 穷举 `ErrorCode`
- 统计 / 序列化错误码
- 对 `onError` 做模式匹配

那么升级到 `1.3+` 时应把 `SHORTHAND_NOT_CLOSED` 一并纳入。

### `1.2.3`：low-level updater 不再作为 root 入口公开类型面

从 `1.2.3` 起，公开接入面收敛到 session-first：

- `parseIncremental(...)`
- `createIncrementalSession(...)`
- 与其配套的 session 结果类型

这意味着如果旧代码直接依赖 root 入口上的 low-level updater 辅助类型 / 导出，升级到 `1.2.3+` 时需要改成 session API 心智模型，而不是继续围绕手动 low-level 更新写类型。

### `1.3.8`：`applyEditWithDiff(...)` 的返回类型升级为结构化 diff 负载

从 `1.3.8` 起，公开类型面不再只有根级 patch 概念，而是新增了成体系的 diff 类型：

- `IncrementalSessionApplyWithDiffResult`
- `TokenDiffResult`
- `StructuralDiffOp`
- `StructuralDiffPath`
- `StructuralDiffPathSegment`

其中最重要的可观察变化是：

- `applyEditWithDiff(...)` 返回的 `diff` 不再只有 `patches` / `unchangedRanges`
- 还会额外带 `ops`，用于表达嵌套 `args` / `children` / text / raw-content 更新

### `1.3.9`：`TokenDiffResult` 新增 `isNoop`

从 `1.3.9` 起：

```ts
interface TokenDiffResult {
    isNoop: boolean;
}
```

这会直接影响下游类型分支：

- 以前只能靠 `patches.length === 0 && ops.length === 0` 自己推断
- 现在可以直接按 `diff.isNoop` 做显式分支

如果你的上层对 diff 结果做了包装类型、序列化协议或 UI 状态机，升级时应该把这个字段一起纳入。

### `1.4.0`：session diff 配置进入公开类型面

从 `1.4.0` 起，`IncrementalSessionOptions` 新增了：

```ts
interface IncrementalSessionOptions {
    diff?: IncrementalDiffRefinementOptions;
}
```

同时新增公开类型：

```ts
interface IncrementalDiffRefinementOptions {
    refinementDepthCap?: number;
    maxComparedNodes?: number;
    maxAnchorCandidates?: number;
    maxOps?: number;
    maxSubtreeNodes?: number;
    maxMilliseconds?: number;
}
```

这意味着 `applyEditWithDiff(...)` 的“预算化细化策略”不再只是内部行为，而是进入了调用方可见、可配置的类型面。

### `1.4.x`：`IncrementalDocument.zones` / `tree` 改为 `readonly`

当前 `1.4.x` 线里，`IncrementalDocument` 的这两个字段已经是：

```ts
interface IncrementalDocument {
    zones: readonly Zone[];
    tree: readonly StructuralNode[];
}
```

### 接入影响

- **运行时语义不变**：这不是“现在才不能改”，而是把原本就不该被外部随意 `push` / `splice` 的快照语义显式写进类型面。
- **编译期约束更严格**：如果你的 TypeScript 代码以前会直接修改 `doc.zones` / `doc.tree`，升级后会开始报类型错误。
- **推荐做法**：把它们当成只读快照使用；如果你确实要做本地变换，先复制到自己的数组里再改。

### 当前最值得升级时检查的类型点

如果你在做版本升级排查，优先检查这些地方：

1. 是否还依赖 `1.2.3` 之前的 low-level updater 导出/类型
2. 是否已经接受 `1.3.8+` 的 `diff.ops`
3. 是否已经接受 `1.3.9+` 的 `diff.isNoop`
4. 是否需要把 `1.4.0+` 的 `sessionOptions.diff` / `diffOptions` 接到你自己的配置层
5. 是否还有代码直接修改 `IncrementalDocument.tree` / `zones`

---

## `1.4.1`：EOF 未闭合 inline 恢复语义

`1.4.1` 对一个很具体、但在编辑器场景里很容易遇到的行为做了调整：

- 输入在 EOF 处留下未闭合 inline
- 且内部已经成功解析出一部分子内容
- 以前恢复逻辑会更偏向“把整段尾巴重新并回一个 text”
- 现在会保留已经解析出的那部分尾部内容，而不是把它们再并回最内层未闭合标签头

### 可观察差异（更完整的 EOF 未闭合 inline 例子）

| 输入 | 旧 | 新 |
|------|----|----|
| `$$bold(hello` | `text("$$bold(hello")` | `text("$$bold("), text("hello")` |
| `$$bold($$italic(hello` | `text("$$italic(hello")` | `text("$$italic("), text("hello")` |
| `$$bold($$italic($$code(x` | `text("$$code(x")` | `text("$$code("), text("x")` |
| `$$bold(hello $$italic(world` | `text("$$bold(hello "), text("$$italic(world")` | `text("$$bold("), text("hello "), text("$$italic("), text("world")` |
| `$$bold(a $$italic(b $$code(c)$$ d` | `text("$$bold(a "), text("$$italic(b "), inline(code, 1ch), text(" d")` | `text("$$bold("), text("a "), text("$$italic("), text("b "), inline(code, 1ch), text(" d")` |
| `$$bold(text)$$$$italic(unclosed` | `inline(bold, 1ch), text("$$italic(unclosed")` | `inline(bold, 1ch), text("$$italic("), text("unclosed")` |

### 这意味着什么

- **合法输入没有变化**：这个差异只发生在 EOF 处存在未闭合 inline 的恢复路径上。
- **错误恢复粒度更细**：已经成功解析出来的尾部内容不会再被一股脑并回最内层未闭合标签头。
- **全量 / 增量一致**：`1.4.1` 之前最需要担心的是整文档路径和增量脏区路径可能走不同恢复语义；现在这点被收敛了。

### 升级建议

如果你的上层逻辑会对**非法输入的恢复树形状**做精确断言（例如某些 editor test fixture、错误恢复快照测试、或依赖“整段合并成一个 text”的兼容层），升级到 `1.4.1` 时需要重新核对这些断言。

如果你的上层只依赖合法输入语义，或者只把非法输入当作“编辑中的暂时中间态”，通常不需要额外改动。
