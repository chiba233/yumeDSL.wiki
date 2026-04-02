# Token Structure

[ParseOptions](en-ParseOptions) | [Stable Token IDs](en-Stable-Token-IDs)

The parser turns DSL text into a token tree. Every node in the tree is a `TextToken`.
Your handler returns a `TokenDraft` (half-finished), the parser adds `id` and `position` to make the final `TextToken`.

---

## The big picture

```
Your DSL text
    │
    ▼
Parser scans
    │
    ├─ Plain text → TextToken { type: "text", value: "Hello ", id: "rt-0" }
    │
    └─ $$bold(world)$$ → calls your handler
                              │
                              ▼
                         Handler returns TokenDraft
                         { type: "bold", value: [...children] }
                              │
                              ▼
                         Parser adds id + position
                              │
                              ▼
                         TextToken { type: "bold", value: [...], id: "rt-1" }
```

---

## `TextToken`

```ts
interface TextToken {
    type: string;                // "text" or the type returned by your handler
    value: string | TextToken[]; // text content or child token array
    id: string;                  // unique within a parse
    position?: SourceSpan;       // source coordinates (only with trackPositions)
    [key: string]: unknown;      // extra fields from handler
}
```

### Fields at a glance

| Field | What it is |
|-------|-----------|
| `type` | `"text"` for plain text, or the `type` your handler returned (usually the tag name like `"bold"`, but can be any string like `"version-note"`) |
| `value` | Text node → `string`; inline/block tag → `TextToken[]` (children); raw tag → `string` (raw content) |
| `id` | Sequential by default `rt-0, rt-1, ...`. For stable IDs → [Stable Token IDs](en-Stable-Token-IDs) |
| `position` | Only when `trackPositions: true`. See [Source Position Tracking](en-Source-Position-Tracking) |
| `[key]` | Whatever extra fields your handler returns. e.g. link's `url`, code's `lang` |

**Discriminate value type:** `typeof token.value === "string"` → text/raw; otherwise → child token array.

---

## `TokenDraft`

```ts
interface TokenDraft {
    type: string;
    value: string | TextToken[];
    [key: string]: unknown;
}
```

What handlers return. Same as `TextToken` but **without `id` and `position`** — the parser adds those.

Handler must set `type` and `value`. Any extra fields are preserved:

```ts
return {
    type: "link",
    value: childTokens,               // required
    url: "https://example.com",       // extra field — kept on final TextToken
};
```

---

## Strong Typing

The base `TextToken` uses an index signature for flexibility, but you can — and should — define precise types for your tags.

### Recommended: `NarrowToken` + `createTokenGuard` <sup>1.1.0+</sup>

Define a token map, then use `createTokenGuard` for zero-boilerplate narrowing:

```ts
import {
    type NarrowToken,
    type NarrowDraft,
    type NarrowTokenUnion,
    createTokenGuard,
    type TextToken,
} from "yume-dsl-rich-text";

// 1. Define a token map — each key is a type, each value is extra fields
interface MyTokenMap {
    text: {};
    bold: {};
    link: { url: string };
    code: { lang: string };
}

// 2. Create a type guard
const is = createTokenGuard<MyTokenMap>();

// 3. Narrow in if branches — TypeScript infers extra fields automatically
function render(token: TextToken): string {
    if (is(token, "text"))  return token.value as string;
    if (is(token, "bold"))  return `<b>${(token.value as TextToken[]).map(render).join("")}</b>`;
    if (is(token, "link"))  return `<a href="${token.url}">${(token.value as TextToken[]).map(render).join("")}</a>`;
    if (is(token, "code"))  return `<pre data-lang="${token.lang}">${token.value}</pre>`;
    return "";
}
```

**Utility types:**

| Type | What it does |
|------|-------------|
| `NarrowToken<TType, TExtra?>` | Narrow a `TextToken` to a specific `type` literal + known extra fields |
| `NarrowDraft<TType, TExtra?>` | Narrow a `TokenDraft` for handler return type annotations |
| `NarrowTokenUnion<TMap>` | Generate a union of `NarrowToken` from a token map — useful for exhaustive `switch` |
| `createTokenGuard<TMap>()` | Create a runtime type guard that narrows `TextToken` by `type` key |

**Handler-side type safety with `NarrowDraft`:**

```ts
import { type NarrowDraft, type TagHandler, parsePipeArgs } from "yume-dsl-rich-text";

type LinkDraft = NarrowDraft<"link", { url: string }>;

const linkHandler: TagHandler = {
    inline: (tokens, ctx): LinkDraft => {
        const args = parsePipeArgs(tokens, ctx);
        return {
            type: "link",
            url: args.text(0),              // ← forget this and TS reports an error
            value: args.materializedTailTokens(1),
        };
    },
};
```

### Alternative: discriminated union (manual)

If you prefer explicit interfaces:

```ts
// 1. Define interfaces per tag
interface PlainText extends TextToken { type: "text"; value: string; }
interface BoldToken extends TextToken { type: "bold"; value: TextToken[]; }
interface LinkToken extends TextToken { type: "link"; url: string; value: TextToken[]; }
interface CodeBlockToken extends TextToken { type: "code"; lang: string; value: string; }

// 2. Union type
type MyToken = PlainText | BoldToken | LinkToken | CodeBlockToken;

// 3. Cast once at parse boundary
const tokens = parseRichText(input, { handlers }) as MyToken[];

// 4. Exhaustive switch
function render(token: MyToken): string {
    switch (token.type) {
        case "text": return token.value;
        case "bold": return `<b>${token.value.map(t => render(t as MyToken)).join("")}</b>`;
        case "link": return `<a href="${token.url}">${token.value.map(t => render(t as MyToken)).join("")}</a>`;
        case "code": return `<pre data-lang="${token.lang}">${token.value}</pre>`;
        default: { const _: never = token; return String(_); }
    }
}
```

### Simple cases: typeof narrowing

Don't want to define interfaces? Runtime `typeof` works too:

```ts
if (token.type === "link" && typeof token.url === "string") {
    console.log("Link to:", token.url);
}
```

Less safe (no exhaustiveness check), but fine for ad-hoc access.
