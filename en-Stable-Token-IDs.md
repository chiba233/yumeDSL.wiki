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
    prefix?: string;                         // default "s"
    fingerprint?: (token: TokenDraft) => string;  // custom fingerprint
}
```

### `prefix`

Prefix for every id. Default `"s"`. Use different prefixes when multiple documents coexist in the same DOM:

```ts
const createIdA = createEasyStableId({ prefix: "doc-a" });  // doc-a-xxx
const createIdB = createEasyStableId({ prefix: "doc-b" });  // doc-b-xxx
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

## Scope: per-parse vs shared

```
Per-parse (recommended)              Shared
┌──────────────────────┐           ┌──────────────────────┐
│ Each parseRichText    │           │ One generator across  │
│ gets a fresh createId │           │ multiple parses       │
│ Docs are independent  │           │ Counter never resets  │
└──────────────────────┘           │ All ids globally unique│
                                    └──────────────────────┘
```

### Per-parse (recommended)

```ts
const tokensA = parseRichText(textA, { handlers, createId: createEasyStableId() });
const tokensB = parseRichText(textB, { handlers, createId: createEasyStableId() });
// A and B may have overlapping ids — fine, they're separate documents
```

### Shared

```ts
const stableId = createEasyStableId({ prefix: "doc" });
const dsl = createParser({ handlers, createId: stableId });
dsl.parse(text1);  // counter starts at 0
dsl.parse(text2);  // counter continues
```

For multi-document editors where tokens are rendered in a single tree. Caveat: re-parsing an earlier doc shifts disambiguation suffixes of later docs.

---

## Integration with createParser

```ts
// Factory level (shared)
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
| `createEasyStableId()` per parse | React/Vue keys, animations, re-render after edits |
| `createEasyStableId()` shared | Multi-document editors, merging multiple parse results |
| Custom `CreateId` function | Database IDs, UUIDs, anything the built-ins don't cover |

---

## Performance

Fresh benchmark numbers from a current re-run (~200 KB input, 5480 tokens, 3348 real tag nodes), comparing `createEasyStableId` against the default sequential ID generator.
Test environment: HiSilicon TaiShan-v110 (Kunpeng 920) 24-core aarch64 / 32 GB / Node v24.14.0.
Each item run 3 rounds × 5 iterations per round (with warmup), averaged across all three rounds.

| API | Default path | stableId | Notes |
|-----|--------------|----------|-------|
| parseRichText | ~51 ms | ~59 ms | ~15% extra overhead |
| parseStructural | ~23 ms | N/A | Structural trees do not generate token ids, so `createId` is not consumed |

The conclusion needs to be split by API: `parseRichText` pays a consistent double-digit percentage overhead because it generates a stable ID for every token, while `parseStructural` does not generate ids at all, so there is no meaningful "default ID vs stableId" comparison there.
The absolute `parseRichText` cost is still modest: FNV-1a is streamed character-by-character and Map-based deduplication is O(1), so on this 200 KB document the extra work is roughly on the order of ten milliseconds.
