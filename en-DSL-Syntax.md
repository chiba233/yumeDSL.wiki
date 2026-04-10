# DSL Syntax

[Getting Started](en-Getting-Started) | [API Reference](en-API-Reference)

yume-dsl-rich-text has three tag forms. Memorize this diagram and you're good:

---

## Three tag forms

```
┌─ Inline ──────────────────────────────────┐
│  $$bold(Hello $$italic(world)$$)$$        │
│                                           │
│  → Opens and closes within text flow      │
│  → Content parsed recursively (nesting!)  │
│  → Most common: bold, italic, links       │
│                                           │
│  Shorthand (1.3): bold(Hello italic(world))│
│  → Requires implicitInlineShorthand       │
│  → Closed by `)` alone, no `$$` wrapper   │
└───────────────────────────────────────────┘

┌─ Raw ─────────────────────────────────────┐
│  $$code(typescript)%                      │
│  const x = 1;                             │
│  %end$$                                   │
│                                           │
│  → Content NOT parsed, kept verbatim      │
│  → Close marker %end$$ must be on own line│
│  → For code blocks, math, etc.            │
└───────────────────────────────────────────┘

┌─ Block ───────────────────────────────────┐
│  $$info(Note)*                            │
│  This is $$bold(important)$$ info.        │
│  *end$$                                   │
│                                           │
│  → Content parsed recursively (like inline)│
│  → Close marker *end$$ must be on own line│
│  → For callouts, warnings, collapsibles   │
└───────────────────────────────────────────┘
```

### Quick comparison

| Form | Syntax | Content parsed? | Close marker | Typical use |
|------|--------|----------------|-------------|------------|
| Inline | `$$tag(content)$$` | Yes | `)$$` in text flow | Bold, links, inline annotations |
| Inline shorthand | `tag(content)` | Yes | `)` in text flow | Same (requires `implicitInlineShorthand`, since 1.3) |
| Raw | `$$tag(arg)% ... %end$$` | No | `%end$$` on its own line | Code, math |
| Block | `$$tag(arg)* ... *end$$` | Yes | `*end$$` on its own line | Callouts, collapsibles |

---

## Tag names

Allowed: `a-z`, `A-Z`, `0-9`, `_`, `-`. First character can't be a digit or `-`.

```
✅ bold  myTag  h1  code_block  custom-tag
❌ 1tag  -tag
```

Want colons, dots, etc.? → [Custom Tag Name Characters](en-Custom-Tag-Name-Characters)

---

## Inline tags

```
$$tagName(content)$$
```

The most common form. Content is parsed recursively, tags can nest:

```
$$bold(Hello $$italic(beautiful)$$ world)$$
```

→ bold wrapping an italic — totally valid. Nest as deep as you want (default limit: 50 levels).

### Implicit inline shorthand

> _Since 1.3_ — requires `implicitInlineShorthand` option enabled.

Inside an inline argument context, registered tag names can use a shorter `name(...)` form — no `$$` prefix needed:

```
$$bold(Hello italic(world))$$
```

is equivalent to:

```
$$bold(Hello $$italic(world)$$)$$
```

**Rules:**

- Only works inside inline args, never at top level.
- Full DSL syntax (`$$tag(...)$$`) always takes priority over shorthand.
- Literal parentheses in shorthand args must be escaped: `\(` and `\)`.
- Only tags registered in `handlers` (and supporting inline form) are recognized as shorthand.

See [ParseOptions — `implicitInlineShorthand`](en-ParseOptions#implicitinlineshorthand) for configuration.

---

## Raw tags

```
$$tagName(arg)%
raw content — not parsed
even $$fake(tags)$$ are kept as-is
%end$$
```

`arg` in parentheses is an optional parameter (e.g., language name for code). `%end$$` must be on its own line.

**Example — code block:**

```
$$code(typescript)%
function greet(name: string) {
    return `Hello, ${name}!`;
}
%end$$
```

Handler receives: `arg = "typescript"`, `content = "function greet(name: string) {...}"`.

---

## Block tags

```
$$tagName(arg)*
content is parsed recursively — other tags work inside
*end$$
```

`*end$$` must be on its own line. For larger structural containers.

**Example — info callout:**

```
$$info(Note)*
This is $$bold(important)$$ information.
*end$$
```

---

## Pipe parameters

Inside any tag's parentheses, `|` separates parameters:

```
$$link(Click here | https://example.com)$$
$$link(Click here | https://example.com | _blank)$$
```

Works in raw/block tags too:

```
$$code(typescript | line-numbers)%
const x = 1;
%end$$
```

Use `parsePipeArgs` / `PipeArgs` in your handler to split them.

### Escaping a literal pipe

Use `\|` for a pipe that shouldn't be treated as a separator:

```
$$tag(a\|b | c)$$
→ two params: "a|b" and "c"
```

---

## Escape sequences

Backslash `\` is the default escape character:

| Sequence | Output | Purpose |
|----------|--------|---------|
| `\(` | `(` | Prevent opening a tag |
| `\)` | `)` | Prevent closing a tag |
| `\|` | `\|` | Prevent pipe separation |
| `\\` | `\` | Literal backslash |
| `\%end$$` | `%end$$` | Prevent raw close marker |
| `\*end$$` | `*end$$` | Prevent block close marker |

The escape character itself can be changed via `SyntaxConfig.escapeChar`. See [Custom Syntax](en-Custom-Syntax).
