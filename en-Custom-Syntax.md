# Custom Syntax

[API Reference](en-API-Reference) | [Custom Tag Name Characters](en-Custom-Tag-Name-Characters)

---

## Overview

Every syntax token -- prefix, open/close delimiters, pipe divider, escape character, and block/raw markers -- can be overridden through `options.syntax`. This lets you adapt the DSL to any host markup without conflicts.

```ts
import { createEasySyntax, parseRichText } from "yume-dsl-rich-text";

const syntax = createEasySyntax({ tagPrefix: "@@" });
// endTag, rawClose, blockClose are derived automatically: ")@@", "%end@@", "*end@@"

const tokens = parseRichText("@@bold(hello)@@", {
    syntax,
    handlers: {
        bold: {
            inline: (tokens, _ctx) => ({ type: "bold", value: tokens }),
        },
    },
});
```

---

## Default Syntax

The following diagram shows where each token appears in the three tag forms:

```text
Inline:   $$tag(content)$$
               ↑       ↑
          tagOpen(  endTag)$$

Nested:   $$tag(fn(x) text)$$
                  ↑ ↑
          tagOpen(  tagClose)   <-- depth tracking keeps inner parens balanced

With arg: $$tag(arg | content)$$
                    ↑
               tagDivider |

Raw:      $$tag(arg)%
                   ↑  raw content (no parsing)
              rawOpen)%
          %end$$
          ↑
          rawClose

Block:    $$tag(arg)*
                   ↑  block content (recursive parsing)
             blockOpen)*
          *end$$
          ↑
          blockClose

Escape:   \)  \\  \|
          ↑
          escapeChar \
```

### `DEFAULT_SYNTAX` values

```ts
import { DEFAULT_SYNTAX } from "yume-dsl-rich-text";

DEFAULT_SYNTAX.tagPrefix   === "$$"       // tag start marker
DEFAULT_SYNTAX.tagOpen     === "("        // opens the tag argument/content
DEFAULT_SYNTAX.tagClose    === ")"        // paired with tagOpen for nested-paren depth matching
DEFAULT_SYNTAX.tagDivider  === "|"        // separates pipe parameters inside (...)
DEFAULT_SYNTAX.endTag      === ")$$"      // closes an inline tag
DEFAULT_SYNTAX.rawOpen     === ")%"       // switches from args to raw content
DEFAULT_SYNTAX.blockOpen   === ")*"       // switches from args to block content
DEFAULT_SYNTAX.rawClose    === "%end$$"   // closes a raw tag (must be on its own line)
DEFAULT_SYNTAX.blockClose  === "*end$$"   // closes a block tag (must be on its own line)
DEFAULT_SYNTAX.escapeChar  === "\\"       // escapes the next syntax token literally
```

> **Warning:** Syntax tokens must remain distinguishable from one another. If two tokens are configured to the same string, behavior is undefined.

---

## Token Dependency

The parser has hard couplings between certain tokens. Breaking these constraints will cause tags to stop working.

| Token        | Constraint                                              | Why                                                                                                                           |
|--------------|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `tagClose`   | **`endTag`, `rawOpen`, `blockOpen` must start with it** | `getTagCloserType` matches these three from the position where `findTagArgClose` stopped -- that position points to `tagClose` |
| `tagOpen`    | Must pair with `tagClose`                               | `findTagArgClose` counts `tagOpen`/`tagClose` for nested depth matching                                                       |
| `endTag`     | Must start with `tagClose`                              | See `tagClose` above                                                                                                          |
| `rawOpen`    | Must start with `tagClose`                              | See `tagClose` above                                                                                                          |
| `blockOpen`  | Must start with `tagClose`                              | See `tagClose` above                                                                                                          |
| `tagPrefix`  | --                                                      | Independent                                                                                                                   |
| `rawClose`   | --                                                      | Independent (whole-line match)                                                                                                |
| `blockClose` | --                                                      | Independent (whole-line match)                                                                                                |
| `tagDivider` | --                                                      | Independent                                                                                                                   |
| `escapeChar` | --                                                      | Independent                                                                                                                   |

The key invariant is: `endTag`, `rawOpen`, and `blockOpen` **must all begin with `tagClose`**. This is because after the parser balances nested `tagOpen`/`tagClose` pairs inside the argument section, it lands on a `tagClose` character and then looks ahead to determine the tag form. If these compound tokens do not start with `tagClose`, the lookahead will never match.

---

## `createEasySyntax(overrides?)` -- recommended

```ts
function createEasySyntax(overrides?: Partial<SyntaxInput>): SyntaxConfig
```

Change the base tokens, and compound tokens stay in sync automatically. This is the **recommended** way to customize syntax. Accepts any subset of `SyntaxInput` -- base tokens drive derivation, explicit compound overrides take precedence.

### Base tokens (you set)

| Token         | Default | Description                    |
|---------------|---------|--------------------------------|
| `tagPrefix`   | `$$`    | Tag start marker               |
| `tagOpen`     | `(`     | Opens argument/content section |
| `tagClose`    | `)`     | Closes balanced paren section  |
| `tagDivider`  | `|`     | Pipe parameter separator       |
| `escapeChar`  | `\`     | Escape character               |

### Compound tokens (auto-derived)

| Token        | Derivation rule                         | Default result |
|--------------|-----------------------------------------|----------------|
| `endTag`     | `tagClose` + `tagPrefix`               | `)$$`          |
| `rawOpen`    | `tagClose` + `%`                       | `)%`           |
| `blockOpen`  | `tagClose` + `*`                       | `)*`           |
| `rawClose`   | `%` + `end` + `tagPrefix`             | `%end$$`       |
| `blockClose` | `*` + `end` + `tagPrefix`             | `*end$$`       |

The `%` and `*` markers and the `end` keyword are fixed parts of the derivation. Only `tagClose` and `tagPrefix` are substituted from your overrides.

### Examples

**Change prefix -- compounds follow:**

```ts
import { createEasySyntax } from "yume-dsl-rich-text";

createEasySyntax({ tagPrefix: "@@" });
// endTag     → ")@@"
// rawClose   → "%end@@"
// blockClose → "*end@@"
// rawOpen, blockOpen unchanged: ")%", ")*"
```

**Change prefix and closer -- compounds adapt to both:**

```ts
createEasySyntax({ tagPrefix: "@@", tagClose: "]" });
// endTag     → "]@@"
// rawOpen    → "]%"
// blockOpen  → "]*"
// rawClose   → "%end@@"
// blockClose → "*end@@"
```

**Change just the divider:**

```ts
createEasySyntax({ tagDivider: ";" });
// All compound tokens stay at defaults
// Only the pipe separator changes: $$tag(arg1;arg2)$$
```

**Explicit compound override takes precedence over derivation:**

```ts
createEasySyntax({
    tagPrefix: "@@",
    rawClose: "<<ENDRAW>>",  // explicit -- derivation skipped for this token
});
// endTag     → ")@@"        (derived)
// rawClose   → "<<ENDRAW>>" (explicit override wins)
// blockClose → "*end@@"     (derived)
```

### When derivation cannot help

If your protocol is irregular -- for example, `rawOpen: "<raw>"` or raw/block forms use different close keywords -- derivation cannot produce the right tokens. Use `createSyntax` instead and specify every token manually.

---

## `createSyntax(overrides?)` -- low-level

```ts
function createSyntax(overrides?: Partial<SyntaxInput>): SyntaxConfig
```

Plain shallow merge with `DEFAULT_SYNTAX`. **No auto-derivation, no validation.** Use this only when you need full manual control over every token.

```ts
import { createSyntax } from "yume-dsl-rich-text";

const syntax = createSyntax({ tagPrefix: "@@", endTag: ")@@" });
// You must update endTag, rawClose, blockClose yourself -- no auto-derivation
```

If you only override `tagPrefix` without updating `endTag`/`rawClose`/`blockClose`, inline tags will not close properly because `endTag` will still be `)$$` while tags open with `@@`.

### Computed `escapableTokens`

Internally, `createSyntax` also computes the `escapableTokens` array -- a deduplicated list of all syntax tokens that can be escaped, sorted by length descending:

```ts
interface SyntaxConfig extends SyntaxInput {
    escapableTokens: string[];
}
```

The tokens included in `escapableTokens` are: `endTag`, `rawOpen`, `blockOpen`, `rawClose`, `blockClose`, `tagOpen`, `tagClose`, `tagDivider`, `escapeChar`. They are sorted longest-first so the escape scanner matches the longest possible token at each position.

### Full manual example

```ts
const syntax = createSyntax({
    tagPrefix: "<<",
    tagOpen: "[",
    tagClose: "]",
    tagDivider: ";",
    endTag: "]>>",
    rawOpen: "]#",
    blockOpen: "]*",
    rawClose: "#end>>",
    blockClose: "*end>>",
    escapeChar: "~",
});
// Parses: <<bold[hello]>>  <<code[ts]#\nconst x = 1;\n#end>>
```

### Note about ambient state and concurrency

Internally, `parseRichText` preserves module-local ambient wrapping (`withSyntax` / `withCreateId`) for backward compatibility in handler utility calls. This is safe for normal synchronous calls, but if you share one module instance across concurrent async request flows, isolate parser work carefully -- or pass `DslContext` explicitly to all handler utilities to eliminate ambient dependency.
