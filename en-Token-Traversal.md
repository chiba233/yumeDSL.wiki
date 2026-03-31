# Token Traversal
[Handler Utilities](en-Handler-Utilities) | [Source Position Tracking](en-Source-Position-Tracking)

Read-only visitor and immutable tree transform for TextToken[].

## walkTokens(tokens, visitor)

```ts
function walkTokens(tokens: TextToken[], visitor: WalkVisitor): void
```

Depth-first **pre-order** traversal. Pure side-effect visitor -- does not modify the tree.

### WalkVisitor

```ts
type WalkVisitor =
    | ((token: TextToken, ctx: TokenVisitContext) => void)
    | Record<string, (token: TextToken, ctx: TokenVisitContext) => void>;
```

Two forms:
1. **Generic function**: called for every token
2. **Record<type, fn>**: called only for tokens whose type matches a key

### TokenVisitContext

```ts
interface TokenVisitContext {
    parent: TextToken | null;  // null for root-level tokens
    depth: number;              // 0 for root level
    index: number;              // position within parent's value array
}
```

### Examples

Collect all tag types:
```ts
const types = new Set<string>();
walkTokens(tokens, (token) => types.add(token.type));
```

Type-based dispatch:
```ts
walkTokens(tokens, {
    bold: (token, ctx) => console.log(`bold at depth ${ctx.depth}`),
    link: (token) => urls.push(token.href as string),
});
```

### Traversal order
Pre-order: parent visited before children. For token tree:
```
text("Hello ") -> bold([text("world")]) -> text("!")
```
Visit order: text("Hello "), bold(...), text("world"), text("!")

## mapTokens(tokens, visitor)

```ts
function mapTokens(tokens: TextToken[], visitor: MapVisitor): TextToken[]
```

Depth-first **post-order** immutable transform. Returns a new tree without mutating the original.

### MapVisitor

```ts
type MapVisitor = (
    token: TextToken,
    ctx: TokenVisitContext,
) => TextToken | TextToken[] | null;
```

Return values:
- **TextToken**: keep/replace the token
- **TextToken[]**: expand one token into multiple siblings
- **null**: remove the token

### Post-order semantics
Children are mapped BEFORE the visitor sees the parent. So when your callback runs, token.value (if array) already contains the mapped children.

### ctx.parent caveat
`ctx.parent` is the ORIGINAL parent, not the post-mapped version. Don't rely on ctx.parent.value to reflect already-mapped children.

### Examples

Remove all "hidden" tokens:
```ts
const visible = mapTokens(tokens, (token) =>
    token.type === "hidden" ? null : token,
);
```

Uppercase all text:
```ts
const shouted = mapTokens(tokens, (token) =>
    token.type === "text" && typeof token.value === "string"
        ? {...token, value: token.value.toUpperCase()}
        : token,
);
```

Unwrap a wrapper -- expand children as siblings:
```ts
const unwrapped = mapTokens(tokens, (token) =>
    token.type === "wrapper" ? (token.value as TextToken[]) : token,
);
```
