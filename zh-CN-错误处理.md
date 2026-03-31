# 错误处理

[源码位置追踪](zh-CN-源码位置追踪) | [Vue 3 渲染](zh-CN-Vue-3-渲染)

解析器**永远不会抛异常**。遇到写错的标签？降级成纯文本，照常输出。
你可以传一个 `onError` 回调来收集错误，也可以完全不管——默认静默忽略。

---

## 错误处理流程

```
DSL 源文本
    │
    ▼
解析器扫描
    │
    ├─ 标签正常 → TextToken（正常输出）
    │
    └─ 标签有问题 → 降级为纯文本
                    │
                    ├─ 有 onError？ → 调用回调，传 ParseError
                    └─ 没有？      → 静默丢弃，继续解析
```

**核心原则：输入再烂也不崩，只是降级。**

---

## onError 回调

```ts
const errors: ParseError[] = [];
parseRichText("$$bold(unclosed", {
    onError: (error) => errors.push(error),
});
// errors[0]:
// {
//   code: "INLINE_NOT_CLOSED",
//   message: "(L1:C1) Inline tag not closed:  >>>$$bold(<<< unclosed",
//   line: 1,
//   column: 1,
//   snippet: " >>>$$bold(<<< unclosed"
// }
```

如果省略 onError：错误被静默丢弃。解析器永远不会抛出异常。

---

## ParseError 接口

```ts
interface ParseError {
    code: ErrorCode;
    message: string;
    line: number;
    column: number;
    snippet: string;
}
```

| 字段 | 什么意思 |
|------|---------|
| `code` | 错误码（ErrorCode 联合类型），可以穷举 switch |
| `message` | 人类可读的错误描述，带 `(L1:C1)` 前缀和 `>>>`...`<<<` 标记 |
| `line` / `column` | 从 1 开始。开了 `trackPositions` 时复用同一张行偏移表 |
| `snippet` | 错误周围的上下文片段，`>>>` `<<<` 标出问题范围 |

---

## 错误码

```ts
type ErrorCode =
    | "DEPTH_LIMIT"
    | "UNEXPECTED_CLOSE"
    | "INLINE_NOT_CLOSED"
    | "BLOCK_NOT_CLOSED"
    | "BLOCK_CLOSE_MALFORMED"
    | "RAW_NOT_CLOSED"
    | "RAW_CLOSE_MALFORMED";
```

| 错误码 | 什么情况 | 触发示例 |
|-------|---------|---------|
| `DEPTH_LIMIT` | 嵌套太深，超过 depthLimit | 51 层 `$$a($$b(...` |
| `UNEXPECTED_CLOSE` | 游离的关闭标签，找不到匹配的开标签 | 单独出现的 `)$$` |
| `INLINE_NOT_CLOSED` | inline 标签开了但没关 | `$$bold(unclosed` |
| `BLOCK_NOT_CLOSED` | block 标签缺少关闭标记 | `$$info()*` 有内容但没有 `*end$$` |
| `BLOCK_CLOSE_MALFORMED` | block 关闭标记在但格式不对 | `*end$$` 没有独占一行 |
| `RAW_NOT_CLOSED` | raw 标签缺少关闭标记 | `$$code()%` 有内容但没有 `%end$$` |
| `RAW_CLOSE_MALFORMED` | raw 关闭标记在但格式不对 | `%end$$` 没有独占一行 |

---

## 优雅降级

解析器**永远不会**在格式错误的输入上抛异常。所有错误场景都走降级路径：

```
错误类型                    降级结果
─────────────────────────────────────────
未注册标签                  → 内容展开为纯文本
不支持的形式                → 整段标记变纯文本
allowForms 限制             → 被禁的形式当不支持处理
未关闭标签                  → 开标记恢复为纯文本
```

### 未注册标签 -> 纯文本

不在 handlers 中的标签：内容作为纯文本展开。

```ts
dsl.parse("$$italic(goodbye)$$");
// italic not registered -> [{type: "text", value: "goodbye"}]
```

### 不支持的形式 -> 回退文本

Handler 只有 inline，标签被用作 raw → 整个标记变为纯文本。

### allowForms 限制 -> 形式被剥离

被禁用的形式即使 handler 支持也被视为不支持。

### 未关闭标签 -> 部分文本恢复

解析器报告错误，开标记作为纯文本恢复。不抛出异常。
