# Deprecated API

[Vue 3 Rendering](en-Vue-3-Rendering) | [Home](Home)

Core parsing API is stable. The items below are **transitional** utility and ambient-state APIs.

---

## In a nutshell

Old code used module-level implicit state (`withSyntax`, `withCreateId`, etc.). New code uses `DslContext` + `ParseOptions` for explicit passing. A few redundant handler factories are also replaced by more general ones.

```
Old way (implicit state)             New way (explicit)
┌──────────────────────┐          ┌──────────────────────┐
│ withSyntax(syntax,   │    →     │ createParser({        │
│   () => parse(...))  │          │   syntax, handlers    │
│                      │          │ })                    │
│ resetTokenIdSeed()   │    →     │ createId:             │
│                      │          │   createEasyStableId()│
└──────────────────────┘          └──────────────────────┘
```

---

## Timeline

**Not removed before September 2026.** Warnings suppressed when `NODE_ENV=production`.

---

## Deprecated list

| Deprecated | Use instead | Warns? | Why deprecated |
|-----------|------------|--------|---------------|
| `withSyntax` | `DslContext` / `createParser({ syntax })` | Yes | Module-level implicit state |
| `getSyntax` | `DslContext` | Yes | Same |
| `withTagNameConfig` | `ParseOptions.tagName` | Yes | Same |
| `withCreateId` | `DslContext` | Yes | Same |
| `resetTokenIdSeed` | `DslContext.createId` | Yes | Module-level ID counter |
| `createPipeBlockHandlers` | `createPipeHandlers` + `block` | No | Redundant |
| `createPipeRawHandlers` | `createPipeHandlers` + `raw` | No | Redundant |
| `createPassthroughTags` | `createSimpleInlineHandlers` | No | Unclear naming |
| `ParseOptions.mode` | Just remove it | No | Only one value |

---

## Migration examples

### withSyntax → createParser

```ts
// Before
withSyntax(customSyntax, () => {
    const tokens = parseRichText("...", { handlers });
});

// After
const dsl = createParser({ syntax: createSyntax(customOverrides), handlers });
const tokens = dsl.parse("...");
```

### resetTokenIdSeed → createEasyStableId

```ts
// Before
resetTokenIdSeed();
const tokens = parseRichText("...", { handlers });

// After
const dsl = createParser({ handlers, createId: createEasyStableId() });
const tokens = dsl.parse("...");
```

### createPipeBlockHandlers → createPipeHandlers

```ts
// Before
const handlers = createPipeBlockHandlers(["info", "warning"]);

// After
const handlers = createPipeHandlers({
    info: {
        block: (args, content, ctx, rawArg) => ({
            type: "info",
            arg: rawArg,
            args: args.parts.map((_, i) => args.text(i)),
            value: content,
        }),
    },
    warning: {
        block: (args, content, ctx, rawArg) => ({
            type: "warning",
            arg: rawArg,
            args: args.parts.map((_, i) => args.text(i)),
            value: content,
        }),
    },
});
```

### createPassthroughTags → createSimpleInlineHandlers

```ts
// Before
const handlers = createPassthroughTags(["bold", "italic"]);

// After
const handlers = createSimpleInlineHandlers(["bold", "italic"]);
```
