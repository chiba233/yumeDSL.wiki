# DslContext
[Exports](en-Exports) | [Source Position Tracking](en-Source-Position-Tracking)

## Interface

```ts
interface DslContext {
    syntax: SyntaxConfig;
    createId?: CreateId;
}
```

Bundles syntax config and token-id generator for a parse session.

## When Do You Need This?

### Writing a custom handler
The parser passes ctx as the last argument. Forward it to utilities:
```ts
link: {
    inline: (tokens, ctx) => {
        const args = parsePipeArgs(tokens, ctx);
        return {type: "link", url: args.text(0), value: args.materializedTailTokens(1)};
    },
}
```

### Calling utilities outside a parse
Construct manually:
```ts
const ctx: DslContext = {syntax: createSyntax(), createId: (draft) => `demo-${draft.type}`};
const args = parsePipeTextArgs("ts | Demo", ctx);
```

### Using createParser without custom handlers
Don't need to think about DslContext at all.

### Old handlers without ctx
Still work (JS ignores extra args), but pipe splitting and escaping fall back to module defaults. If you switch to custom syntax, handlers will silently use wrong delimiters. Adding ctx is a one-line fix.

## Resolution Order (internal)

When ctx is omitted from utility functions:
1. Builder utilities: fall back to getSyntax() (module default)
2. Escape utilities: accept DslContext, bare SyntaxConfig, or getSyntax()
3. createToken: accept DslContext, bare CreateId, or module-level counter

## Future
ctx will become required in a future major version.
