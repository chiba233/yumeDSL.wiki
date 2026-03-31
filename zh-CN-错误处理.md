# 错误处理
[源码位置追踪](zh-CN-源码位置追踪) | [Vue 3 渲染](zh-CN-Vue-3-渲染)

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

### code
类型为 ErrorCode 联合类型——可进行穷举 switch。

### message
人类可读，带有 (L{line}:C{column}) 前缀和 `>>>`...`<<<` 代码片段标记。

### line / column
从 1 开始。当 trackPositions 激活时，复用相同的行偏移表。

### snippet
错误周围的上下文，带有 `>>>` `<<<` 标记指示问题范围。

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

| 错误码 | 含义 | 触发示例 |
|------|---------|-----------------|
| DEPTH_LIMIT | 嵌套超过 depthLimit | 51 层 `$$a($$b(...` |
| UNEXPECTED_CLOSE | 无匹配开标签的游离关闭标签 | 单独的 `)$$` |
| INLINE_NOT_CLOSED | Inline 标签已打开但从未关闭 | `$$bold(unclosed` |
| BLOCK_NOT_CLOSED | 缺少 block 关闭标记 | `$$info()*` 有内容但没有 `*end$$` |
| BLOCK_CLOSE_MALFORMED | Block 关闭标记存在但格式错误 | `*end$$` 不在独立行上 |
| RAW_NOT_CLOSED | 缺少 raw 关闭标记 | `$$code()%` 有内容但没有 `%end$$` |
| RAW_CLOSE_MALFORMED | Raw 关闭标记存在但格式错误 | `%end$$` 不在独立行上 |

## 优雅降级

解析器**永远不会**在格式错误的输入上抛出异常。它降级为纯文本并可选地通过 onError 报告。

### 未注册标签 -> 纯文本
不在 handlers 中的标签：内容作为纯文本展开。
```ts
dsl.parse("$$italic(goodbye)$$");
// italic not registered -> [{type: "text", value: "goodbye"}]
```

### 不支持的形式 -> 回退文本
Handler 只有 inline，标签被用作 raw -> 整个标记变为纯文本。

### allowForms 限制 -> 形式被剥离
被禁用的形式即使 handler 支持也被视为不支持。

### 未关闭标签 -> 部分文本恢复
解析器报告错误，开标记作为纯文本恢复。不抛出异常。
