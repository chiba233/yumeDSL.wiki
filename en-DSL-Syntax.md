# DSL Syntax

[Getting Started](en-Getting-Started) | [API Reference](en-API-Reference)

yume-dsl-rich-text uses a simple, unambiguous tag syntax with three forms: **inline**, **raw**, and **block**. All delimiters are configurable via [Custom Syntax](en-Custom-Syntax).

---

## Tag Names

Tag names follow these rules:

- Allowed characters: `a-z`, `A-Z`, `0-9`, `_`, `-`
- The first character must **not** be a digit or `-`

Valid examples: `bold`, `myTag`, `h1`, `code_block`, `custom-tag`

Invalid examples: `1tag` (starts with digit), `-tag` (starts with hyphen)

Tag name characters can be customized with `createTagNameConfig` (see [Custom Syntax](en-Custom-Syntax)).

---

## Tag Forms

### Inline Tags

```
$$tagName(content)$$
```

- Content is parsed **recursively** -- tags inside the content are recognized and parsed.
- Opens and closes within the flow of text. No special line requirements.
- This is the most common form, used for text-level markup like bold, italic, and links.

**Simple example:**

```
$$bold(Hello world)$$
```

**Nested example -- inline tags can nest inside each other:**

```
$$bold(Hello $$italic(beautiful)$$ world)$$
```

This produces a bold token containing a text node, an italic token, and another text node.

**Deeply nested example:**

```
$$bold(A $$italic(B $$underline(C)$$ D)$$ E)$$
```

### Raw Tags

```
$$tagName(arg)%
raw content here — not parsed
anything goes, even $$fake(tags)$$
%end$$
```

- Content is **not** parsed recursively. Everything between the markers is captured as a verbatim string.
- The close marker `%end$$` must appear **on its own line** (with optional leading/trailing whitespace).
- The `arg` in parentheses is optional and typically carries metadata (e.g., a language name for code blocks).

**Example -- a code block:**

```
$$code(typescript)%
function greet(name: string) {
    return `Hello, ${name}!`;
}
%end$$
```

The handler receives `arg = "typescript"` and `content = "function greet(name: string) {\n    return \`Hello, ${name}!\`;\n}"`.

### Block Tags

```
$$tagName(arg)*
block content here — parsed recursively
*end$$
```

- Content **is** parsed recursively, just like inline tags.
- The close marker `*end$$` must appear **on its own line**.
- Used for larger structural containers like callouts, admonitions, or collapsible sections.

**Example -- an info callout with nested inline tags:**

```
$$info(Note)*
This is $$bold(important)$$ information.
*end$$
```

---

## Pipe Parameters

Inside the opening parentheses of any tag, the `|` character separates parameters:

```
$$link(Click here|https://example.com)$$
```

The handler receives the full argument string and can split it into individual parameters using `parsePipeArgs` or the `PipeArgs` helpers.

**Multiple parameters:**

```
$$link(Click here|https://example.com|_blank)$$
```

**Pipe parameters in raw/block tags:**

```
$$code(typescript|line-numbers)%
const x = 1;
%end$$
```

**Escaping a literal pipe:**

Use `\|` to include a pipe character that should not be treated as a separator:

```
$$tag(a\|b|c)$$
```

This produces two parameters: `a|b` and `c`.

---

## Escape Sequences

The backslash `\` is the default escape character. The following sequences are recognized inside DSL content:

| Sequence | Produces | Purpose |
|---|---|---|
| `\(` | Literal `(` | Prevent opening a tag argument |
| `\)` | Literal `)` | Prevent closing a tag argument |
| `\|` | Literal `|` | Prevent pipe parameter separation |
| `\\` | Literal `\` | Produce a literal backslash |
| `\%end$$` | Literal `%end$$` | Prevent raw-tag close marker |
| `\*end$$` | Literal `*end$$` | Prevent block-tag close marker |

### Configurable escape character

The escape character defaults to `\` but can be changed via the `escapeChar` field in `SyntaxConfig`. For example, setting `escapeChar: "~"` would make `~(`, `~)`, `~|`, and `~~` the recognized escape sequences instead.

See [Custom Syntax](en-Custom-Syntax) for full syntax configuration details.

---

## Summary

| Form | Syntax | Recursive | Close marker |
|---|---|---|---|
| Inline | `$$tag(content)$$` | Yes | `)$$` in text flow |
| Raw | `$$tag(arg)% ... %end$$` | No | `%end$$` on its own line |
| Block | `$$tag(arg)* ... *end$$` | Yes | `*end$$` on its own line |
