# Token 遍历
[处理器工具函数](zh-CN-处理器工具函数) | [源码位置追踪](zh-CN-源码位置追踪)

用于 TextToken[] 的只读访问器和不可变树变换。

## walkTokens(tokens, visitor)

```ts
function walkTokens(tokens: TextToken[], visitor: WalkVisitor): void
```

深度优先**前序**遍历。纯副作用访问器——不修改树。

### WalkVisitor

```ts
type WalkVisitor =
    | ((token: TextToken, ctx: TokenVisitContext) => void)
    | Record<string, (token: TextToken, ctx: TokenVisitContext) => void>;
```

两种形式：
1. **通用函数**：对每个 token 调用
2. **Record<type, fn>**：仅对类型匹配 key 的 token 调用

### TokenVisitContext

```ts
interface TokenVisitContext {
    parent: TextToken | null;  // null for root-level tokens
    depth: number;              // 0 for root level
    index: number;              // position within parent's value array
}
```

### 示例

收集所有标签类型：
```ts
const types = new Set<string>();
walkTokens(tokens, (token) => types.add(token.type));
```

基于类型的分发：
```ts
walkTokens(tokens, {
    bold: (token, ctx) => console.log(`bold at depth ${ctx.depth}`),
    link: (token) => urls.push(token.href as string),
});
```

### 遍历顺序
前序：父节点在子节点之前访问。对于 token 树：
```
text("Hello ") -> bold([text("world")]) -> text("!")
```
访问顺序：text("Hello "), bold(...), text("world"), text("!")

## mapTokens(tokens, visitor)

```ts
function mapTokens(tokens: TextToken[], visitor: MapVisitor): TextToken[]
```

深度优先**后序**不可变变换。返回新树，不修改原始树。

### MapVisitor

```ts
type MapVisitor = (
    token: TextToken,
    ctx: TokenVisitContext,
) => TextToken | TextToken[] | null;
```

返回值：
- **TextToken**：保留/替换该 token
- **TextToken[]**：将一个 token 展开为多个兄弟节点
- **null**：移除该 token

### 后序语义
子节点在访问器看到父节点之前就已被映射。因此当你的回调运行时，token.value（如果是数组）已包含映射后的子节点。

### ctx.parent 注意事项
`ctx.parent` 是**原始**父节点，而非映射后的版本。不要依赖 ctx.parent.value 来反映已映射的子节点。

### 示例

移除所有 "hidden" token：
```ts
const visible = mapTokens(tokens, (token) =>
    token.type === "hidden" ? null : token,
);
```

将所有文本转为大写：
```ts
const shouted = mapTokens(tokens, (token) =>
    token.type === "text" && typeof token.value === "string"
        ? {...token, value: token.value.toUpperCase()}
        : token,
);
```

展开包装器——将子节点展开为兄弟节点：
```ts
const unwrapped = mapTokens(tokens, (token) =>
    token.type === "wrapper" ? (token.value as TextToken[]) : token,
);
```
