# Custom Tag Name Characters

[Custom Syntax](en-Custom-Syntax) | [Handler Helpers](en-Handler-Helpers)

---

## Overview

By default, tag names allow `a-z`, `A-Z`, `0-9`, `_`, `-` (the first character must not be a digit or `-`). The `createTagNameConfig` function and the `tagName` option let you override these rules to support namespaced tags, digit-start tags, or any other naming convention.

---

## `createTagNameConfig(overrides?)`

```ts
function createTagNameConfig(overrides?: Partial<TagNameConfig>): TagNameConfig
```

Controls which characters the parser accepts in tag names. Performs a partial merge with `DEFAULT_TAG_NAME` -- provide only the functions you want to change, and the rest falls back to the defaults.

### Parameters

| Parameter   | Type                      | Description                                                    |
|-------------|---------------------------|----------------------------------------------------------------|
| `overrides` | `Partial<TagNameConfig>`  | Optional. Partial object with `isTagStartChar` and/or `isTagChar` functions to override. |

### Return value

A full `TagNameConfig` object with both functions defined:

```ts
interface TagNameConfig {
    /** Decide whether a character may start a tag name. */
    isTagStartChar: (char: string) => boolean;
    /** Decide whether a character may appear after the first tag-name character. */
    isTagChar: (char: string) => boolean;
}
```

---

## `DEFAULT_TAG_NAME`

| Function         | Default accepts              | Role                      | Example match               |
|------------------|------------------------------|---------------------------|-----------------------------|
| `isTagStartChar` | `a-z`, `A-Z`, `_`           | First character of a tag  | `$$bold(` -- `b`            |
| `isTagChar`      | `a-z`, `A-Z`, `0-9`, `_`, `-` | Remaining characters    | `$$my-tag(` -- `y`, `-`, `t`, `a`, `g` |

Both functions receive a single character (string of length 1) and return `boolean`.

Characters not accepted by `isTagStartChar` at position 0 cause the parser to skip the potential tag entirely (treated as plain text). Characters not accepted by `isTagChar` at subsequent positions cause the tag name to end at that point.

---

## Examples

### Example 1: Allow colon in tag names (`ui:button`)

By default, `$$ui:button(...)$$` fails because `:` is not in `isTagChar`. To allow namespaced tag names:

```ts
import { createParser, createTagNameConfig } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        "ui:button": {
            inline: (value, _ctx) => ({ type: "ui:button", value }),
        },
    },
    // Only override isTagChar -- isTagStartChar keeps the default.
    tagName: createTagNameConfig({
        isTagChar: (char) => /[A-Za-z0-9_-]/.test(char) || char === ":",
    }),
});

dsl.parse("Click $$ui:button(Submit)$$");
// [
//   { type: "text", value: "Click ", id: "rt-0" },
//   { type: "ui:button",
//     value: [{ type: "text", value: "Submit", id: "rt-1" }],
//     id: "rt-2" },
// ]
```

### Example 2: Allow digit start (`1tag`)

By default, `$$1tag(...)$$` fails because digits are not in `isTagStartChar`. To allow digit-start tag names:

```ts
import { parseRichText } from "yume-dsl-rich-text";

parseRichText("$$1tag(hello)$$", {
    handlers: {
        "1tag": {
            inline: (v, _ctx) => ({ type: "1tag", value: v }),
        },
    },
    tagName: {
        isTagStartChar: (char) => /[A-Za-z0-9_]/.test(char),
    },
});
// [
//   { type: "1tag",
//     value: [{ type: "text", value: "hello", id: "rt-0" }],
//     id: "rt-1" },
// ]
```

Note that only `isTagStartChar` was overridden here. `isTagChar` keeps its default (`a-z`, `A-Z`, `0-9`, `_`, `-`).

### Example 3: Direct partial object vs `createTagNameConfig`

You can pass a plain partial object directly to the `tagName` option -- `createTagNameConfig` is optional and just provides a convenience wrapper for the merge:

**Using `createTagNameConfig` (explicit merge):**

```ts
const dsl = createParser({
    handlers: { /* ... */ },
    tagName: createTagNameConfig({
        isTagChar: (char) => /[A-Za-z0-9_-]/.test(char) || char === ":",
    }),
});
```

**Using a plain partial object (implicit merge by the parser):**

```ts
const dsl = createParser({
    handlers: { /* ... */ },
    tagName: {
        isTagChar: (char) => /[A-Za-z0-9_-]/.test(char) || char === ":",
    },
});
```

Both are equivalent. When you pass a partial object directly to `tagName`, the parser internally calls `createTagNameConfig(options.tagName)` to fill in the missing functions from `DEFAULT_TAG_NAME`.

### Example 4: Allow dots for version-like tags (`v2.1`)

```ts
import { createParser, createTagNameConfig } from "yume-dsl-rich-text";

const dsl = createParser({
    handlers: {
        "v2.1": {
            inline: (v, _ctx) => ({ type: "version-note", version: "2.1", value: v }),
        },
    },
    tagName: createTagNameConfig({
        isTagStartChar: (char) => /[A-Za-z0-9_]/.test(char),
        isTagChar: (char) => /[A-Za-z0-9_.\-]/.test(char),
    }),
});

dsl.parse("See $$v2.1(release notes)$$");
```

---

## Notes

- `createTagNameConfig` is a pure utility -- it does not mutate any global state.
- The `tagName` option is available on all parser entry points: `createParser`, `parseRichText`, `stripRichText`, `parseStructural`.
- When using `createParser`, the `tagName` option merges one level deep with per-call overrides (since 1.0.11). If both `defaults.tagName` and `overrides.tagName` are present, the override functions take precedence while unspecified functions fall back to the defaults.
- Tag name validation only controls which characters the *parser* accepts. It does not validate against the `handlers` map -- a syntactically valid tag name that has no registered handler simply degrades to plain text.
