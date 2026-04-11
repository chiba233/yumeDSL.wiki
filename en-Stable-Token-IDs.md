# Stable Token IDs

[Token Structure](en-Token-Structure) | [Writing Tag Handlers](en-Writing-Tag-Handlers)

## The plain-English version

Every token has an `id`. Its purpose is simple: **let frameworks know "this token is the same one as last time"**.

React's `key`, Vue's `:key`, CSS animation anchors — they all rely on the id staying the same across re-renders.

**The problem:** default ids are sequential (`rt-0, rt-1, rt-2`...). Add a sentence at the beginning, and every id after it shifts. The framework thinks everything changed → full tree re-render → animations break.

**The fix:** `createEasyStableId()` — generates ids based on **what the token contains**, not where it sits.

```
Default sequential IDs:              Stable IDs:

"Hello "     → rt-0                 "Hello "     → s-a1b2c3
$$bold(world)$$ → rt-1              $$bold(world)$$ → s-x7y8z9

After inserting text at the start:   After inserting text at the start:

"New "       → rt-0  ← stolen       "New "       → s-p4q5r6  ← new
"Hello "     → rt-1  ← shifted!     "Hello "     → s-a1b2c3  ← unchanged!
$$bold(world)$$ → rt-2  ← shifted!  $$bold(world)$$ → s-x7y8z9  ← unchanged!
```

---

## How to use

```ts
import { createEasyStableId, parseRichText } from "yume-dsl-rich-text";

const tokens = parseRichText("Hello $$bold(world)$$", {
    handlers,
    createId: createEasyStableId(),
});
// Editing "Hello" → "Hi" does NOT change the bold token's id
```

That's it. Details below.

---

## How it works internally (five steps)

```
TokenDraft                     Final ID
    │                              ▲
    ▼                              │
① Fingerprint             ⑤ Disambiguate
   type + value              1st: s-abc
   recursive serialization   2nd: s-abc-1
    │                        3rd: s-abc-2
    ▼                              ▲
② FNV-1a hash             ④ Track seen hashes
   32-bit, fast, good dist     Map<key, count>
    │                              ▲
    ▼                              │
③ Format → "s-{hash_base36}" ─────┘
```

1. **Fingerprint** — serialize token's `type` + `value` into a string (nested children recursed)
2. **Hash** — FNV-1a 32-bit, fast, good distribution, non-cryptographic
3. **Format** — `{prefix}-{hash_base36}`, default prefix `"s"`, so ids look like: `s-1a2b3c4`
4. **Track** — Map records how many times each key appeared
5. **Disambiguate** — first occurrence used as-is, second gets `-1`, third `-2`...

---

## Options

```ts
function createEasyStableId(options?: EasyStableIdOptions): CreateId

interface EasyStableIdOptions {
    prefix?: string;                                // default "s"
    fingerprint?: (token: TokenDraft) => string;    // custom fingerprint
    disambiguationScope?: "parse" | "lifetime";     // default "parse"
}
```

### `prefix`

Prefix for every id. Default `"s"`. Use different prefixes when multiple documents coexist in the same DOM:

```ts
const createIdA = createEasyStableId({ prefix: "doc-a" });  // doc-a-xxx
const createIdB = createEasyStableId({ prefix: "doc-b" });  // doc-b-xxx
```

### `disambiguationScope`

Controls when the disambiguation counter resets. Default `"parse"`.

- **`"parse"` (default)** — counter and hash cache are automatically reset at the start of each `parseRichText` call. A shared generator produces identical IDs for identical inputs across parses.
- **`"lifetime"`** — counter accumulates over the generator's entire lifetime, never resets. Use when you need globally unique IDs across multiple parses.

```ts
// Parse scope (default): same generator produces same IDs across parses
const stableId = createEasyStableId();
const dsl = createParser({ handlers, createId: stableId });
dsl.parse("$$bold(hi)$$");  // bold id = s-xxx
dsl.parse("$$bold(hi)$$");  // bold id = s-xxx (same!)

// Lifetime scope: counter carries across parses
const stableId = createEasyStableId({ disambiguationScope: "lifetime" });
const dsl = createParser({ handlers, createId: stableId });
dsl.parse("$$bold(hi)$$");  // bold id = s-xxx
dsl.parse("$$bold(hi)$$");  // bold id = s-xxx-1 (different!)
```

### `fingerprint`

Controls what goes into the hash. Default is `type + value` (recursive), so two identical bold tokens collide (disambiguated by suffix).

**Scenario: code tags have a `lang` field, same content with different languages would collide by default.** Include lang:

```ts
const createId = createEasyStableId({
    fingerprint: (t) => {
        const lang = typeof t.lang === "string" ? t.lang : "";
        const value = typeof t.value === "string" ? t.value : "";
        return `${t.type}:${lang}:${value}`;
    },
});
```

**Scenario: content changes but structure doesn't, distinguish only by type + order:**

```ts
const createId = createEasyStableId({
    fingerprint: (t) => t.type,
});
// All bold tokens share base hash, disambiguated by order: s-xyz, s-xyz-1, s-xyz-2
```

---

## Stability guarantees

What stays stable and what doesn't — you need to know this before choosing this API:

| Scenario | Stable? | Why |
|----------|---------|-----|
| Edit a different token's content | **Yes** | Each token's hash is independent |
| Append new tokens at the end | **Yes** | New hash, no impact on existing |
| Insert token with unique fingerprint before existing ones | **Yes** | New hash doesn't collide |
| Insert token with duplicate fingerprint before a duplicate | **Partially** | Disambiguation suffixes shift |
| Delete a token that had duplicates | **Partially** | Remaining suffixes may change |
| Change the token's own content | **That token changes**, others don't | Fingerprint changed → hash changed |

**On collisions:** 32-bit hash, 2^32 possibilities. With typical document sizes (hundreds to thousands of tokens), collisions are extremely unlikely. Disambiguation guarantees ids are always unique, but colliding tokens share a base key. Fine for UI keys. **Don't use as database primary keys.**

---

## Scope: fresh per call vs shared reuse

```
Fresh per call                       Shared reuse (default parse scope)
┌──────────────────────┐           ┌──────────────────────────┐
│ Each parseRichText    │           │ One generator across      │
│ gets a fresh createId │           │ multiple parses           │
│ Docs are independent  │           │ Counter auto-resets each  │
└──────────────────────┘           │ parse → same input = same │
                                    │ id                        │
                                    └──────────────────────────┘
```

### Fresh per call

```ts
const tokensA = parseRichText(textA, { handlers, createId: createEasyStableId() });
const tokensB = parseRichText(textB, { handlers, createId: createEasyStableId() });
// A and B may have overlapping ids — fine, they're separate documents
```

### Shared reuse (recommended)

```ts
// Same generator reused — default parse scope auto-resets each parse
const stableId = createEasyStableId({ prefix: "doc" });
const dsl = createParser({ handlers, createId: stableId });
dsl.parse(text1);  // bold(hi) → doc-xxx
dsl.parse(text1);  // bold(hi) → doc-xxx (same input = same id)
```

When you need globally unique IDs across parses, use `disambiguationScope: "lifetime"`:

```ts
const stableId = createEasyStableId({ prefix: "doc", disambiguationScope: "lifetime" });
const dsl = createParser({ handlers, createId: stableId });
dsl.parse(text1);  // bold(hi) → doc-xxx
dsl.parse(text1);  // bold(hi) → doc-xxx-1 (counter not reset, different id)
```

For multi-document editors where tokens are rendered in a single tree. Caveat: re-parsing an earlier doc shifts disambiguation suffixes of later docs.

---

## Integration with createParser

```ts
// Factory level (shared — default parse scope auto-resets each parse)
const dsl = createParser({
    handlers,
    createId: createEasyStableId({ prefix: "app" }),
});

// Per-parse override (independent)
const tokens = dsl.parse(text, {
    createId: createEasyStableId({ prefix: "page" }),
});
// Per-parse createId wins over factory-level
```

---

## Disambiguation example

```ts
const tokens = parseRichText("$$bold(hi)$$ and $$bold(hi)$$", {
    handlers,
    createId: createEasyStableId(),
});

// Both bold tokens have identical content → same fingerprint → same hash
// tokens[1].id === "s-a1b2c3"     ← first bold, no suffix
// tokens[2].id === "s-a1b2c3-1"   ← second bold, gets -1
// A third would be s-a1b2c3-2, and so on
```

---

## When to use which

| Strategy | Best for |
|----------|---------|
| Default sequential `rt-N` | Static content, throwaway renders, tests |
| `createEasyStableId()` parse scope (default) | React/Vue keys, animations, re-render after edits |
| `createEasyStableId({ disambiguationScope: "lifetime" })` | Multi-document editors, merging multiple parse results |
| Custom `CreateId` function | Database IDs, UUIDs, anything the built-ins don't cover |

---

## Performance (v1.1.9)

Measured on `1.1.9` with ~200 KB input (`204,804` bytes), comparing `createEasyStableId` against the default sequential ID generator.
Test environment: HiSilicon TaiShan-v110 (Kunpeng 920) 24-core aarch64 / 32 GB / Node v24.14.0.
5 independent process runs, 20 samples each (with warmup), reporting median of medians.

| API | Default path | stableId | Notes |
|-----|--------------|----------|-------|
| parseRichText | ~23.3 ms | ~29.9 ms | ~28% extra overhead |
| parseStructural | ~20.9 ms | N/A | Structural trees do not generate token ids, so `createId` is not consumed |

The conclusion needs to be split by API: `parseRichText` pays a consistent double-digit percentage overhead because it generates a stable ID for every token, while `parseStructural` does not generate ids at all, so there is no meaningful "default ID vs stableId" comparison there.
The absolute extra cost of `parseRichText` is roughly `~6.6 ms` on this 200 KB document.

### Complexity notes

`1.1.9` introduced two structural optimizations to the default fingerprint hash:

1. **Child-array caching**: the generator closure maintains a `WeakMap<TextToken[], number>`.
   Because `createToken`'s `{ ...draft, id }` spread shares the `draft.value` array reference,
   child arrays are always pre-cached in the bottom-up `createToken` flow. Each `hashDraft`
   call drops from O(subtree size) to O(type.length), reducing total hashing cost across a
   full parse from **O(N × depth)** to **O(N)**.

2. **Iterative collection + bottom-up hashing**: for manually constructed deep `TokenDraft`
   trees (not via `createToken`), an iterative DFS collects uncached arrays and hashes them
   in reverse order — fully stack-safe, no recursion.

For flat documents (the dominant shape in this benchmark) these optimizations have negligible
impact — leaf token values are strings with no subtree traversal. The real benefit is in
deep-nesting scenarios: trees with thousands of levels no longer trigger O(N²) redundant traversal.
