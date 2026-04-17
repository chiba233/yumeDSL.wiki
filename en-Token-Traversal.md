# Token Traversal

[Handler Utilities](en-Handler-Utilities) | [Source Position Tracking](en-Source-Position-Tracking)

The parser gives you a token tree. Now you need to actually **do things with it**.
This module provides three tools: a read-only `walkTokens` (look around), an immutable `mapTokens` (build a new tree), and a shorthand `filterTokens` (prune the tree).

---

## Architecture

```
                    TextToken[]
                        │
           ┌────────────┼────────────┐
           ▼            ▼            ▼
      walkTokens   mapTokens   filterTokens
   (read-only)   (transform)  (based on mapTokens)
           │            │            │
      pre-order    post-order   post-order
      DFS          DFS          keep / drop
           │       children
           ▼       first → parent   ▼
    side-effect         ▼       filtered tree
     callbacks    new TextToken[]
```

In short:
- **walkTokens** = walk through a museum with a notebook — look, don't touch
- **mapTokens** = photocopy a painting and edit the copy — original stays untouched
- **filterTokens** = trim away the parts you don't want while keeping the remaining paintings in their original layout

---

## walkTokens(tokens, visitor)

```ts
function walkTokens(tokens: TextToken[], visitor: WalkVisitor): void
```

Depth-first **pre-order** traversal — visits the parent before recursing into children. Pure side-effects, never modifies the tree.

### Two ways to write a visitor

```ts
// Style 1: generic function — called on every token
walkTokens(tokens, (token, ctx) => {
    console.log(token.type, ctx.depth);
});

// Style 2: type-based dispatch — only fires for types you care about
walkTokens(tokens, {
    bold: (token, ctx) => console.log(`bold at depth ${ctx.depth}`),
    link: (token) => urls.push(token.url as string),
});
```

### What's in ctx

```ts
interface TokenVisitContext {
    parent: TextToken | null;  // enclosing token, null at root
    depth: number;              // nesting depth, 0 at root
    index: number;              // position among siblings
}
```

### Traversal order visualized

```
Input tree:  text("Hello ") → bold([ text("world") ]) → text("!")

Visit order:
  ①  text("Hello ")     depth=0
  ②  bold(...)           depth=0
  ③    text("world")     depth=1   ← child of bold
  ④  text("!")           depth=0
```

Parent before children, left to right within the same level.

### Real-world example

Collect every tag type that appears in the tree:
```ts
const types = new Set<string>();
walkTokens(tokens, (token) => types.add(token.type));
// types → Set { "text", "bold", "link", ... }
```

---

## mapTokens(tokens, visitor)

```ts
function mapTokens(tokens: TextToken[], visitor: MapVisitor): TextToken[]
```

Depth-first **post-order** immutable transform — maps all children before the parent gets its turn. Returns a brand-new tree; the original is never touched.

### The return value decides everything

```ts
type MapVisitor = (
    token: TextToken,
    ctx: TokenVisitContext,
) => TextToken | TextToken[] | null;
```

| Return value | Effect |
|--------------|--------|
| `TextToken` | Keep or replace this node |
| `TextToken[]` | Expand one node into multiple siblings |
| `null` | Remove this node |

### Why post-order?

```
Original tree:  bold([ text("hello"), em([ text("world") ]) ])

Map order:
  ①  text("hello")    ← leaves first
  ②  text("world")    ← leaves first
  ③  em(...)           ← children already mapped; em sees the new subtree
  ④  bold(...)         ← root last
```

**The payoff:** when your callback sees `bold`, `token.value` already contains the mapped children. You can safely make decisions based on their new state.

### ctx.parent caveat

`ctx.parent` is always the **original** parent (before mapping). In a single-pass post-order walk, the parent hasn't been mapped yet when its children are processed, so the mapped version simply doesn't exist. Don't rely on `ctx.parent.value` to reflect already-mapped children.

### Real-world examples

Remove all `hidden` nodes:
```ts
const visible = mapTokens(tokens, (token) =>
    token.type === "hidden" ? null : token,
);
```

Uppercase all text:
```ts
const shouted = mapTokens(tokens, (token) =>
    token.type === "text" && typeof token.value === "string"
        ? { ...token, value: token.value.toUpperCase() }
        : token,
);
```

Unwrap a wrapper — promote children to siblings:
```ts
const unwrapped = mapTokens(tokens, (token) =>
    token.type === "wrapper" ? (token.value as TextToken[]) : token,
);
```

---

## filterTokens(tokens, predicate)

```ts
function filterTokens<T extends TextToken = TextToken>(
    tokens: TextToken[],
    predicate: (token: TextToken, ctx: TokenVisitContext) => boolean,
): T[]
```

Shorthand for `mapTokens` — keeps nodes where `predicate` returns `true`, removes the rest.
Its semantics are **tree pruning**, not a flat filter over a flattened token list.
Kept nodes stay nested in place, and rejected subtrees are removed where they stand.

Equivalent to:

```ts
mapTokens(tokens, (token, ctx) => predicate(token, ctx) ? token : null)
```

### Type-predicate narrowing

When the predicate is a type guard, the return type narrows automatically:

```ts
interface LinkToken extends TextToken { type: "link"; url: string }

const links = filterTokens(tokens, (t): t is LinkToken => t.type === "link");
// links: LinkToken[]
```

### Real-world examples

Remove all `hidden` nodes (equivalent to `mapTokens` returning `null`, but more readable):

```ts
const visible = filterTokens(tokens, (token) => token.type !== "hidden");
```

Keep only nodes at depth ≤ 2:

```ts
const shallow = filterTokens(tokens, (_token, ctx) => ctx.depth <= 2);
```

If what you actually want is “collect every matching node into a flat list”, use `walkTokens(...)` and push matches yourself instead of using `filterTokens(...)`.

---

## Performance

Measured on a ~200 KB document (9,165 render tokens, 9,165 total nodes visited).
Environment: Kunpeng 920 aarch64 / Node v24.14.0. Data represents the average of 5 independent process runs.

| Operation | Time | Notes |
|-----------|------|-------|
| **walkTokens** | **0.50 ms** | Pre-order DFS, visits all 9,165 nodes |
| **mapTokens** identity | **1.21 ms** | Returns same tree unchanged |
| **mapTokens** transform | **1.55 ms** | Renames `bold` → `strong` across entire tree |

Both are ~1.5ms on a 200 KB document — effectively free in any real pipeline.
