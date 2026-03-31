# Stable Token IDs

[Token Structure](en-Token-Structure) | [Writing Tag Handlers](en-Writing-Tag-Handlers)

Token IDs identify each node in the parsed token tree. They are used as React/Vue keys, animation targets, diffing anchors, and any scenario where you need to refer back to a specific token across re-renders or re-parses. yume-dsl-rich-text provides two strategies: the default sequential counter and content-based stable IDs via `createEasyStableId`.

---

## Default Sequential IDs

By default, every `parseRichText` call assigns IDs in a simple sequential pattern:

```
rt-0, rt-1, rt-2, rt-3, ...
```

The counter resets at the start of each `parseRichText` invocation. This means:

- **Deterministic within a single call:** the same input always produces the same IDs.
- **Fragile across edits:** inserting a token earlier in the source text shifts every subsequent ID. If you had `rt-3` pointing to a bold token, adding a new token before it bumps it to `rt-4`.

```ts
import { parseRichText } from "yume-dsl-rich-text";

// First parse
const tokens1 = parseRichText("Hello $$bold(world)$$", { handlers });
// tokens1[0].id === "rt-0"  (text: "Hello ")
// tokens1[1].id === "rt-1"  (bold: "world")

// Insert new content before "Hello"
const tokens2 = parseRichText("Prefix $$italic(new)$$ Hello $$bold(world)$$", { handlers });
// tokens2[0].id === "rt-0"  (text: "Prefix ")
// tokens2[1].id === "rt-1"  (italic: "new")  <-- was bold's ID!
// tokens2[2].id === "rt-2"  (text: " Hello ")
// tokens2[3].id === "rt-3"  (bold: "world")  <-- shifted from rt-1
```

For static content or throwaway renders, sequential IDs are perfectly fine. For anything where ID stability matters (animations, keyed lists, persistence), use `createEasyStableId`.

---

## `createEasyStableId(options?)`

```ts
function createEasyStableId(options?: EasyStableIdOptions): CreateId
```

Returns a **parse-session scoped, stateful** `CreateId` generator that produces content-based IDs using FNV-1a 32-bit hashing. Instead of depending on stream position, the ID is derived from what the token _contains_.

### How It Works Internally

The generator follows a five-step process for each token:

1. **Compute fingerprint** of the token. The default fingerprint serializes `type` + `value` recursively. For a token with string value, it produces `type:value`. For a token with nested children, it produces `type:[child1,child2,...]` where each child is fingerprinted the same way. If a custom `fingerprint` function is provided, it is called instead.

2. **Hash the fingerprint** using FNV-1a 32-bit. This is a fast, non-cryptographic hash with good distribution. When using the default fingerprint, the hash is computed incrementally (feeding characters directly into the FNV state) without building an intermediate string, for performance.

3. **Format the ID** as `{prefix}-{hash_base36}`. The hash is converted to base-36 (digits + lowercase letters) for compact representation. With the default prefix `"s"`, a typical ID looks like `s-1a2b3c4`.

4. **Track seen hashes** in an internal `Map<string, number>`. The map records how many times each formatted key has been produced during this generator's lifetime.

5. **Disambiguate collisions.** The first occurrence of a key is used as-is. The second gets a `-1` suffix, the third `-2`, and so on:
   - First: `s-abc`
   - Second: `s-abc-1`
   - Third: `s-abc-2`

### `EasyStableIdOptions`

```ts
interface EasyStableIdOptions {
  /** Prefix prepended to every generated ID. Default: "s". */
  prefix?: string;

  /**
   * Custom fingerprint function.
   * Receives the TokenDraft and returns a string used as hash input.
   * Default: type + value (recursive for nested tokens).
   */
  fingerprint?: (token: TokenDraft) => string;
}
```

---

### `prefix`

The string prepended to every generated ID, separated by a dash. Default is `"s"`.

Change this when you have multiple independent document contexts whose tokens might end up in the same DOM or data store and you want to avoid any ambiguity:

```ts
// Document A tokens: "doc-a-1a2b3c4", "doc-a-5e6f7g8", ...
const createIdA = createEasyStableId({ prefix: "doc-a" });

// Document B tokens: "doc-b-9h0i1j2", ...
const createIdB = createEasyStableId({ prefix: "doc-b" });
```

The prefix is purely cosmetic for the hash computation -- it does not affect the hash value itself, only the final formatted string.

---

### `fingerprint`

A custom function that controls what content is fed into the hash. It receives a `TokenDraft` and must return a string. That string is then hashed with FNV-1a 32-bit to produce the ID.

The default fingerprint uses `type` + `value`, recursing into nested `TextToken[]` values. This means two tokens with the same type and content always produce the same base hash.

**Important:** `TokenDraft` has an index signature (`[key: string]: unknown`), so handler-attached fields like `lang`, `href`, or `level` are accessible but typed as `unknown`. You must narrow before use.

#### Custom Fingerprint Example: Including `lang`

If your code handler attaches a `lang` field, two code blocks with different languages but the same content would collide under the default fingerprint. Include `lang` to differentiate them:

```ts
const createId = createEasyStableId({
  fingerprint: (t) => {
    const lang = typeof t.lang === "string" ? t.lang : "";
    const value = typeof t.value === "string" ? t.value : "";
    return `${t.type}:${lang}:${value}`;
  },
});

const tokens = parseRichText(input, { handlers, createId });
// A code block with lang="ts" and a code block with lang="py"
// now get different IDs even if the code content is identical.
```

#### Custom Fingerprint Example: Ignoring Value

If you want IDs based only on type and position within their type (useful when content is expected to change but structure is not):

```ts
const createId = createEasyStableId({
  fingerprint: (t) => t.type,
});
// All "bold" tokens share the base hash, disambiguated by order: s-xyz, s-xyz-1, s-xyz-2
// All "link" tokens share a different base hash: s-abc, s-abc-1
```

---

### Stability Guarantees

Understanding what is and is not stable is critical for choosing this strategy:

| Scenario | Stable? | Explanation |
|---|---|---|
| Edit content of a different token | Yes | Each token's hash is independent; changing one has zero effect on others. |
| Append new tokens at the end | Yes | Existing tokens keep their IDs. New tokens get new hashes. |
| Insert a token with a **unique** fingerprint before existing ones | Yes | The new token gets its own hash. Existing tokens are unaffected. |
| Insert a token with a **duplicate** fingerprint before an existing duplicate | **Partially** | The new token claims the unsuffixed ID. The previously unsuffixed token shifts to `-1`, the previous `-1` shifts to `-2`, etc. |
| Delete a token that had duplicates | **Partially** | Remaining duplicates may shift their suffix numbers. |
| Change a token's content (its fingerprint changes) | The changed token gets a new ID. All other tokens are unaffected. |

**On hash collisions:** FNV-1a 32-bit has 2^32 possible outputs. With typical document sizes (hundreds to low thousands of tokens), collisions are extremely unlikely. However, they are theoretically possible -- two tokens with completely different fingerprints could produce the same hash. The disambiguation counter still guarantees unique IDs in this case, but the tokens would share a base key. This is perfectly acceptable for UI keying (React keys, Vue `:key`, animation targets). **Do not use these IDs as database primary keys** where global uniqueness is required.

---

### Basic Usage Example

```ts
import { createEasyStableId, parseRichText } from "yume-dsl-rich-text";

const handlers = {
  ...createSimpleInlineHandlers(["bold", "italic"]),
};

const tokens = parseRichText("Hello $$bold(world)$$", {
  handlers,
  createId: createEasyStableId(),
});

// tokens[0].id === "s-xxxxxxx"   (text: "Hello ")
// tokens[1].id === "s-yyyyyyy"   (bold: "world")
// Editing "Hello" to "Hi" does NOT change the bold token's ID.
```

---

### Disambiguation Example

When two tokens produce the same fingerprint (and therefore the same hash), disambiguation kicks in automatically:

```ts
const tokens = parseRichText("$$bold(hi)$$ and $$bold(hi)$$", {
  handlers,
  createId: createEasyStableId(),
});

// Both bold tokens have type="bold" and value containing "hi"
// They produce the same fingerprint and the same hash.
//
// tokens[0].id === "s-x1y2z3"     (text: " and " gets a different hash)
// tokens[1].id === "s-a1b2c3"     (first bold: "hi") -- unsuffixed
// tokens[2].id === "s-a1b2c3-1"   (second bold: "hi") -- disambiguated
//
// Note: the text token between them has a completely different hash,
// so it does not interfere with the bold disambiguation counter.
```

If a third identical `$$bold(hi)$$` were added, it would receive `s-a1b2c3-2`.

---

### Scope

The generator is **stateful** -- the `Map` used for disambiguation lives inside the closure returned by `createEasyStableId()`. How you wire the generator determines the scope of uniqueness.

#### Per-Parse Scope (Recommended)

Each parse invocation gets a fresh generator. IDs are independent across documents. Disambiguation counters reset for each parse.

```ts
import { parseRichText, createEasyStableId } from "yume-dsl-rich-text";

// Each call to parseRichText gets its own generator:
const tokensA = parseRichText(textA, {
  handlers,
  createId: createEasyStableId(),
});

const tokensB = parseRichText(textB, {
  handlers,
  createId: createEasyStableId(),
});

// tokensA and tokensB may contain overlapping IDs -- that is fine
// because they belong to independent documents.
```

This is the recommended approach for most use cases. It keeps each document self-contained.

#### Shared Scope

A single generator is reused across multiple parse calls. The disambiguation counter carries over, so all IDs across all parses are globally unique within that generator's lifetime.

```ts
import { createParser, createEasyStableId } from "yume-dsl-rich-text";

const stableId = createEasyStableId({ prefix: "doc" });
const dsl = createParser({ handlers, createId: stableId });

dsl.parse(text1); // counter starts at 0
dsl.parse(text2); // counter continues from where text1 left off
```

Use shared scope when tokens from multiple parses coexist in the same collection (e.g., a multi-document editor where all tokens are rendered in a single tree).

**Caveat:** With shared scope, re-parsing an earlier document without re-parsing later ones will shift the disambiguation suffixes of the later documents. If you need fully independent re-parsing, use per-parse scope.

---

### Integration with `createParser`

When using the factory API, you can pass `createId` at the factory level or override it per-parse:

```ts
import { createParser, createEasyStableId } from "yume-dsl-rich-text";

// Factory-level default (shared scope):
const dsl = createParser({
  handlers,
  createId: createEasyStableId({ prefix: "app" }),
});

// Per-parse override (independent scope):
const tokens = dsl.parse(text, {
  createId: createEasyStableId({ prefix: "page" }),
});
```

The per-parse `createId` takes precedence over the factory-level one.

---

### When to Use Which Strategy

| Strategy | Best for |
|---|---|
| Default sequential (`rt-N`) | Static content, one-shot renders, tests, quick prototyping |
| `createEasyStableId()` per parse | React/Vue keyed lists, animations, any UI where tokens are re-rendered after edits |
| `createEasyStableId()` shared | Multi-document editors, token stores that merge multiple parse results |
| Custom `CreateId` function | Database-backed IDs, UUIDs, or any scheme not covered by the built-in options |
