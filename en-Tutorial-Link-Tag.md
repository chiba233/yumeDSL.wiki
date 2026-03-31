# Tutorial: Building a Link Tag from Scratch

[<< Home](Home)

This tutorial walks you through building a `$$link(url | display text)$$` tag from an empty project. Every step explains **why**, not just what. By the end you will understand how the parser recognizes tags, how handlers give them meaning, and how pipe utilities split parameters.

**Prerequisites:** You know TypeScript and npm. You have never used yume-dsl-rich-text before.

---

## What We're Building

The end goal is a tag that looks like this in source text:

```
$$link(https://example.com | click here)$$
```

When parsed, that tag produces a token like this:

```json
{
  "type": "link",
  "url": "https://example.com",
  "value": [
    { "type": "text", "value": "click here", "id": "rt-1" }
  ],
  "id": "rt-0"
}
```

A renderer (which you write separately) might turn that token into HTML:

```html
<a href="https://example.com">click here</a>
```

The parser's job is to produce the token tree. Rendering is always your responsibility. This separation is deliberate: the same token tree can drive Vue components, React elements, plain HTML strings, terminal output, or anything else.

---

## Step 1: Install and Create a Minimal Parser

### 1.1 Install the Package

```bash
mkdir link-tag-tutorial && cd link-tag-tutorial
npm init -y
npm install yume-dsl-rich-text
```

If you use TypeScript (recommended), also install `tsx` so you can run `.ts` files directly:

```bash
npm install -D typescript tsx
```

### 1.2 Create a File with an Empty Parser

Create `tutorial.ts`:

```ts
import { createParser } from "yume-dsl-rich-text";

// Create a parser with NO handlers at all.
const dsl = createParser({
  handlers: {},
});

const tokens = dsl.parse("Hello, world!");
console.log(JSON.stringify(tokens, null, 2));
```

Run it:

```bash
npx tsx tutorial.ts
```

### 1.3 Observe the Output

```json
[
  { "type": "text", "value": "Hello, world!", "id": "rt-0" }
]
```

The entire input became a single text token. **Why?** Because the parser has no registered handlers. When it sees `$$` in the input, it checks whether the characters after `$$` form a tag name that exists in the `handlers` map. With an empty map, nothing matches, so `$$` is treated as ordinary text and collected into the text buffer.

This is an important principle: **unrecognized tags degrade gracefully to plain text**. The parser never throws on unknown tags. It simply passes them through as-is.

Now try parsing something that looks like a tag:

```ts
const tokens2 = dsl.parse("Visit $$link(https://example.com)$$ today");
console.log(JSON.stringify(tokens2, null, 2));
```

Output:

```json
[
  { "type": "text", "value": "Visit $$link(https://example.com)$$ today", "id": "rt-0" }
]
```

Still plain text. The parser saw `$$link(`, but "link" is not in the handler map, so it treated the entire sequence as literal characters. No error, no crash -- just text.

---

## Step 2: Register a Simple Inline Tag First

Before tackling `link`, let's start with something simpler: a `bold` tag. This lets you see the machinery in isolation before adding pipe-parameter complexity.

### 2.1 Add a bold Handler

Update `tutorial.ts`:

```ts
import {
  createParser,
  createSimpleInlineHandlers,
} from "yume-dsl-rich-text";

const dsl = createParser({
  handlers: {
    ...createSimpleInlineHandlers(["bold"]),
  },
});

const tokens = dsl.parse("This is $$bold(important)$$ text.");
console.log(JSON.stringify(tokens, null, 2));
```

### 2.2 Observe the Output

```json
[
  { "type": "text", "value": "This is ", "id": "rt-0" },
  {
    "type": "bold",
    "value": [
      { "type": "text", "value": "important", "id": "rt-2" }
    ],
    "id": "rt-1"
  },
  { "type": "text", "value": " text.", "id": "rt-3" }
]
```

Three tokens now. Let's understand each field of a `TextToken`:

| Field | Type | Meaning |
|---|---|---|
| `type` | `string` | The semantic kind. `"text"` for plain text, or whatever your handler returns (here `"bold"`). |
| `value` | `string \| TextToken[]` | For `"text"` tokens, a string. For tag tokens, an array of child tokens (the parsed content inside the parentheses). |
| `id` | `string` | A unique identifier for this token within the parse. Default format is `rt-0`, `rt-1`, etc. Useful for keying UI elements (React `key`, Vue `:key`). |

**Why is `value` an array for `bold`?** Because the content inside `$$bold(...)$$` is recursively parsed. The word "important" becomes a text token inside the bold token. If you wrote `$$bold(very $$italic(important)$$)$$`, the bold token's `value` array would contain a text token ("very "), an italic token, and the italic token's value would contain "important". It's trees all the way down.

---

## Step 3: Understand What Happens Inside `$$bold(hello)$$`

This is the most important section of the tutorial. Let's trace what the parser does character by character. Understanding this will make everything else click.

The input is: `This is $$bold(hello)$$ text.`

### The Parser's Perspective

**Phase 1 -- Scanning ordinary text**

The parser maintains a cursor position (`i`) and a text buffer. It walks the input one character at a time:

1. `i=0`: `T` -- not a special sequence. Append to buffer.
2. `i=1`: `h` -- same.
3. ...continues through `This is `...
4. `i=8`: `$` -- this is the first character of `tagPrefix` (`$$`). The parser checks: does `$$` appear at this position? Yes. Could this be a tag?

**Phase 2 -- Attempting tag recognition**

5. The parser reads characters after `$$`: `b`, `o`, `l`, `d`. These are all valid tag name characters (lowercase ASCII letters by default).
6. `i=14`: `(` -- this is `tagOpen`. The parser now knows this is a tag opening: tag name is `"bold"`.
7. **Critical check:** Is `"bold"` in the `handlers` map? Yes -- we registered it with `createSimpleInlineHandlers`. If it were NOT registered, the parser would abandon the tag attempt and dump `$$bold(` into the text buffer as ordinary characters.

**Phase 3 -- Finding the matching close**

8. Content starts at position 15 (after the `(`).
9. The parser scans forward looking for the closing `)$$` (`endTag`), while also tracking nested parentheses. If you wrote `$$bold(a (parenthesized) note)$$`, the parser would not be fooled by the `)` inside -- it tracks depth.
10. At position 20, it finds `)$$`. The content between `(` and `)$$` is `"hello"`.

**Phase 4 -- Recursive parse of content**

11. The parser recursively parses the content `"hello"` with the same handlers and settings. Since `"hello"` contains no tag syntax, it produces a single text token: `{ type: "text", value: "hello" }`.

**Phase 5 -- Calling the handler**

12. The parser looks up the `"bold"` handler and calls its `inline` method, passing the recursively-parsed tokens and a `DslContext`.
13. `createSimpleInlineHandlers` created this handler:
    ```ts
    inline: (tokens, ctx) => ({
      type: "bold",
      value: materializeTextTokens(tokens, ctx),
    })
    ```
14. `materializeTextTokens` unescapes any DSL escape sequences in text leaves (e.g., `\|` becomes `|`). For plain `"hello"`, nothing changes.
15. The handler returns a `TokenDraft`: `{ type: "bold", value: [{ type: "text", value: "hello", id: "rt-2" }] }`.

**Phase 6 -- Wrapping and continuing**

16. The parser assigns an `id` to the draft, producing a full `TextToken`.
17. It flushes the text buffer (`"This is "`) as a text token, appends the bold token, and continues scanning from after `)$$`.
18. The remaining ` text.` becomes another text token.

**Why this matters:** The parser's tag recognition depends entirely on what names are in the `handlers` map. The syntax (`$$`, `(`, `)$$`) is fixed, but the tag names are yours. Register `"bold"` and the parser sees bold tags. Don't register it and the same characters are plain text.

---

## Step 4: Your First Manual Handler -- link Without Pipes

Now let's build toward `link`. First, a simple version that treats the entire content as a URL -- no pipe splitting yet.

```ts
import {
  createParser,
  extractText,
  materializeTextTokens,
} from "yume-dsl-rich-text";

const dsl = createParser({
  handlers: {
    link: {
      inline: (tokens, ctx) => ({
        type: "link",
        url: extractText(tokens),
        value: materializeTextTokens(tokens, ctx),
      }),
    },
  },
});

const tokens = dsl.parse("Visit $$link(https://example.com)$$");
console.log(JSON.stringify(tokens, null, 2));
```

Output:

```json
[
  { "type": "text", "value": "Visit ", "id": "rt-0" },
  {
    "type": "link",
    "url": "https://example.com",
    "value": [
      { "type": "text", "value": "https://example.com", "id": "rt-2" }
    ],
    "id": "rt-1"
  }
]
```

**What's happening:**
- `extractText(tokens)` walks the token tree and concatenates all text content into a flat string. We use this for the `url` field because URLs are plain strings.
- `materializeTextTokens(tokens, ctx)` returns the token array with escape sequences resolved. We use this for `value` because the display text might contain nested tags someday.

The problem: `url` and `value` are identical. The display text IS the URL. That's not useful for real links -- you want `$$link(https://example.com | click here)$$` where the URL and display text are separate.

---

## Step 5: Add Pipe Parameters

### 5.1 How Pipes Work

Inside `$$tag(...)$$`, the `|` character is the **pipe divider**. It separates parameters. For example:

```
$$link(https://example.com | click here)$$
```

Here there are two segments:
- Segment 0: `https://example.com`
- Segment 1: `click here`

**Important:** The parser itself does NOT split pipes. It parses the entire content between `(` and `)$$` as a single token stream. The `|` characters are present as literal text in the tokens your handler receives. Pipe splitting happens in YOUR handler, using utility functions.

**Why this design?** Because not every tag wants pipe splitting. A `$$bold(hello | world)$$` tag might want the `|` to be literal text. By leaving pipe splitting to handlers, each tag decides its own parameter convention.

### 5.2 Rewrite the Handler with parsePipeArgs

```ts
import {
  createParser,
  parsePipeArgs,
} from "yume-dsl-rich-text";

const dsl = createParser({
  handlers: {
    link: {
      inline: (tokens, ctx) => {
        const args = parsePipeArgs(tokens, ctx);
        return {
          type: "link",
          url: args.text(0),
          value: args.materializedTailTokens(1),
        };
      },
    },
  },
});

const tokens = dsl.parse("Visit $$link(https://example.com | click here)$$!");
console.log(JSON.stringify(tokens, null, 2));
```

### 5.3 Understand Each Line

**`parsePipeArgs(tokens, ctx)`**

Takes the raw token array and the DSL context. It scans text tokens for unescaped `|` characters and splits the tokens into segments (called "parts"). Returns a `PipeArgs` object with convenience accessors.

**Why pass `ctx`?** Because the pipe divider character is configurable via syntax options. The default is `|`, but if someone customized the syntax, `ctx.syntax.tagDivider` would be different. Passing `ctx` ensures the correct divider is used.

**`args.text(0)`**

Gets segment 0 as a plain string: unescaped and trimmed. For our input, that's `"https://example.com"`.

- "Unescaped" means DSL escape sequences are resolved: `\|` becomes `|`, `\\` becomes `\`, etc.
- "Trimmed" means leading/trailing whitespace is stripped. The raw segment is `"https://example.com "` (with a trailing space before the `|`), but `.text()` trims it.

**`args.materializedTailTokens(1)`**

Gets everything from segment 1 **onward** as a materialized (unescaped) token array. "Tail" means it collects segment 1, segment 2, segment 3, etc., and flattens them into a single token array.

**Why "tail" instead of just segment 1?** In a richer design, the display text might itself contain pipes. For example, imagine a tooltip tag: `$$tooltip(hover text | line one | line two)$$` where segments 1+ are all part of the tooltip content. `materializedTailTokens(1)` handles this pattern cleanly.

For our link tag, the display text is a single segment, so `materializedTailTokens(1)` and `materializedTokens(1)` would produce the same result. But using the tail version is a good habit.

### 5.4 Observe the Output

```json
[
  { "type": "text", "value": "Visit ", "id": "rt-0" },
  {
    "type": "link",
    "url": "https://example.com",
    "value": [
      { "type": "text", "value": "click here", "id": "rt-3" }
    ],
    "id": "rt-1"
  },
  { "type": "text", "value": "!", "id": "rt-4" }
]
```

The `url` is the clean string `"https://example.com"`. The `value` array contains the display text as tokens. This is exactly what we wanted.

---

## Step 6: Handle Edge Cases

### 6.1 No Pipe -- URL Only

What if someone writes `$$link(https://example.com)$$` with no pipe?

```ts
const tokens = dsl.parse("$$link(https://example.com)$$");
```

In this case, `parsePipeArgs` finds no `|`, so there is only one segment (index 0). When you call:
- `args.text(0)` -- returns `"https://example.com"` (the URL, works fine)
- `args.text(1)` -- returns `""` (no segment 1, falls back to empty string)
- `args.materializedTailTokens(1)` -- returns `[]` (no segments from index 1 onward, falls back to empty array)

So `value` would be an empty array `[]`. That's probably not what you want -- if there's no display text, the URL itself should be the display text.

### 6.2 Add a Fallback

```ts
link: {
  inline: (tokens, ctx) => {
    const args = parsePipeArgs(tokens, ctx);
    const url = args.text(0);
    const displayTokens = args.materializedTailTokens(1);

    return {
      type: "link",
      url,
      value: displayTokens.length > 0
        ? displayTokens
        : args.materializedTokens(0),
    };
  },
},
```

Now when there's no pipe, `value` falls back to the materialized tokens of segment 0 (the URL itself). The output for `$$link(https://example.com)$$` becomes:

```json
{
  "type": "link",
  "url": "https://example.com",
  "value": [
    { "type": "text", "value": "https://example.com", "id": "rt-1" }
  ],
  "id": "rt-0"
}
```

### 6.3 Escaped Pipe in the URL

What if the URL itself contains a `|` character? (Some APIs use pipes in query strings.)

```
$$link(https://example.com/api?a=1\|b=2 | API docs)$$
```

The `\|` is an escaped pipe. The parser keeps it in the token stream as `\|` (the escape char followed by `|`). When `parsePipeArgs` scans for dividers, it recognizes `\|` as an escaped sequence and does NOT split there. Only the unescaped `|` between the URL and "API docs" causes a split.

Then when you call `args.text(0)`, the unescape step converts `\|` to `|`, giving you the clean URL: `"https://example.com/api?a=1|b=2"`.

**You don't need to do anything special.** The escape handling is built into the parser and the pipe utilities. Users write `\|` to include a literal pipe, and it just works.

### 6.4 Nested Tags in Display Text

The display text can contain other tags:

```
$$link(https://example.com | click $$bold(here)$$)$$
```

Because the parser recursively parses the content inside `$$link(...)$$`, the `$$bold(here)$$` becomes a bold token inside the link's content tokens. When `parsePipeArgs` splits by pipe, the bold token falls into segment 1 (it's not a text token, so it's never scanned for `|`). The final `value` array would be:

```json
[
  { "type": "text", "value": "click ", "id": "rt-3" },
  {
    "type": "bold",
    "value": [
      { "type": "text", "value": "here", "id": "rt-5" }
    ],
    "id": "rt-4"
  }
]
```

Nested tags just work -- no extra effort needed.

---

## Step 7: Use createPipeHandlers Instead

All the manual work in Steps 4-6 is a great learning exercise, but for production code you can use the `createPipeHandlers` helper. It wraps the `parsePipeArgs` ceremony for you.

### 7.1 The Concise Version

```ts
import {
  createParser,
  createPipeHandlers,
} from "yume-dsl-rich-text";

const dsl = createParser({
  handlers: {
    ...createPipeHandlers({
      link: {
        inline: (args, _ctx) => ({
          type: "link",
          url: args.text(0),
          value: args.materializedTailTokens(1),
        }),
      },
    }),
  },
});
```

**What changed:**
- Instead of writing `inline: (tokens, ctx) => { const args = parsePipeArgs(tokens, ctx); ... }`, you write `inline: (args, _ctx) => { ... }`.
- `createPipeHandlers` calls `parsePipeArgs` for you and passes the result as the first argument.
- The handler definition uses the `PipeHandlerDefinition` interface, which accepts `inline`, `raw`, and `block` methods that receive `PipeArgs` directly.

### 7.2 Adding the Fallback

If you want the URL-as-display-text fallback from Step 6.2:

```ts
...createPipeHandlers({
  link: {
    inline: (args, _ctx) => {
      const url = args.text(0);
      const display = args.materializedTailTokens(1);
      return {
        type: "link",
        url,
        value: display.length > 0 ? display : args.materializedTokens(0),
      };
    },
  },
}),
```

The logic is the same as the manual version, but the boilerplate of extracting `tokens` and `ctx` and calling `parsePipeArgs` is gone.

### 7.3 When to Use Manual Handlers vs. createPipeHandlers

| Situation | Use |
|---|---|
| Tag uses pipe-separated parameters | `createPipeHandlers` |
| Tag treats all content as a single value (no pipes) | `createSimpleInlineHandlers` |
| Tag needs conditional logic, validation, or side effects | Manual `TagHandler` |
| Tag needs access to the raw token array before pipe splitting | Manual `TagHandler` |

For most pipe-based tags, `createPipeHandlers` is the right choice.

---

## Step 8: Render It

The parser produces tokens. Rendering is a separate concern. Here's a minimal renderer that converts a token tree to an HTML string -- just to show the complete picture.

### 8.1 A Simple HTML String Renderer

```ts
import type { TextToken } from "yume-dsl-rich-text";

function renderTokens(tokens: TextToken[]): string {
  return tokens.map(renderToken).join("");
}

function renderToken(token: TextToken): string {
  switch (token.type) {
    case "text":
      // token.value is a string for text tokens
      return escapeHtml(token.value as string);

    case "bold":
      return `<strong>${renderTokens(token.value as TextToken[])}</strong>`;

    case "link":
      return `<a href="${escapeAttr(token.url as string)}">${renderTokens(token.value as TextToken[])}</a>`;

    default:
      // Unknown token type -- render children if present, otherwise the value
      if (Array.isArray(token.value)) {
        return renderTokens(token.value);
      }
      return escapeHtml(String(token.value));
  }
}

function escapeHtml(s: string): string {
  return s.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
}

function escapeAttr(s: string): string {
  return escapeHtml(s).replace(/"/g, "&quot;");
}
```

### 8.2 Using the Renderer

```ts
const tokens = dsl.parse("Visit $$link(https://example.com | click $$bold(here)$$)$$!");
const html = renderTokens(tokens);
console.log(html);
```

Output:

```
Visit <a href="https://example.com">click <strong>here</strong></a>!
```

### 8.3 Why Rendering Is Separate

The parser knows nothing about HTML, Vue, React, or any rendering target. This is by design:

1. **Framework agnostic.** The same token tree drives a Vue recursive component, a React `createElement` tree, an HTML string, or a terminal ANSI sequence.
2. **Security boundary.** Your renderer decides what is safe. The parser does not inject HTML. If you want to sanitize URLs (e.g., block `javascript:` schemes), that logic lives in your renderer, not the parser.
3. **Testability.** You can unit-test your parser output (plain JSON) independently from your rendering logic.

For a production Vue 3 renderer, see [Vue 3 Rendering](en-Vue-3-Rendering).

---

## Complete Example

Here is the complete, self-contained tutorial file with the fallback-enabled link handler:

```ts
import {
  createParser,
  createPipeHandlers,
  createSimpleInlineHandlers,
} from "yume-dsl-rich-text";
import type { TextToken } from "yume-dsl-rich-text";

// ── 1. Create the parser ──

const dsl = createParser({
  handlers: {
    ...createSimpleInlineHandlers(["bold", "italic"]),
    ...createPipeHandlers({
      link: {
        inline: (args, _ctx) => {
          const url = args.text(0);
          const display = args.materializedTailTokens(1);
          return {
            type: "link",
            url,
            value: display.length > 0 ? display : args.materializedTokens(0),
          };
        },
      },
    }),
  },
});

// ── 2. Parse ──

const input = "Visit $$link(https://example.com | click $$bold(here)$$)$$ for details.";
const tokens = dsl.parse(input);

// ── 3. Render (minimal HTML string) ──

function renderTokens(t: TextToken[]): string {
  return t.map(renderToken).join("");
}

function renderToken(token: TextToken): string {
  switch (token.type) {
    case "text":
      return token.value as string;
    case "bold":
      return `<strong>${renderTokens(token.value as TextToken[])}</strong>`;
    case "italic":
      return `<em>${renderTokens(token.value as TextToken[])}</em>`;
    case "link":
      return `<a href="${token.url}">${renderTokens(token.value as TextToken[])}</a>`;
    default:
      return Array.isArray(token.value) ? renderTokens(token.value) : String(token.value);
  }
}

console.log(renderTokens(tokens));
// → Visit <a href="https://example.com">click <strong>here</strong></a> for details.
```

---

## What You Learned

1. **Without handlers, everything is text.** The parser only recognizes tags whose names appear in the `handlers` map.
2. **The parser's job is recognition and recursion.** It sees `$$tagName(`, matches the tag name, finds the matching close, recursively parses the content, and calls your handler.
3. **Handlers give meaning.** Your handler decides the token's `type`, which fields it carries, and how its children are processed.
4. **Pipes are a handler-level concern.** The parser delivers raw tokens; `parsePipeArgs` splits them by `|`; your handler decides which segment is which parameter.
5. **Escape sequences propagate correctly.** `\|` in the source becomes a literal `|` in unescaped output. The parser and utilities handle this transparently.
6. **Rendering is separate.** The token tree is a data structure. How it becomes HTML, Vue components, or anything else is entirely up to you.

---

**Next steps:**
- [Handler Helpers](en-Handler-Helpers) -- all the bulk-registration helpers
- [Handler Utilities](en-Handler-Utilities) -- every utility function (`parsePipeArgs`, `extractText`, `materializeTextTokens`, etc.) in detail
- [Vue 3 Rendering](en-Vue-3-Rendering) -- drop-in recursive Vue component for rendering token trees
