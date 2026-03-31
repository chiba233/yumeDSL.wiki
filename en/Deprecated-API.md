# Deprecated API
[Vue 3 Rendering](Vue-3-Rendering) | [Home](../Home)

Core parsing API is stable. Some utility and ambient-state APIs are transitional.

## Timeline
Not removed before **September 2026**. Warnings suppressed when NODE_ENV=production.

## Deprecation Warnings
Ambient-state APIs emit one-time console.warn when called by user code. Internal calls from parseRichText suppressed. parseStructural warns only when ambient state differs from defaults.

## Deprecated Exports

| Export | Signature | Use Instead | Warns | Reason |
|--------|-----------|-------------|-------|--------|
| withSyntax | `<T>(syntax: SyntaxConfig, fn: () => T) => T` | DslContext | Yes | Module-level implicit state |
| getSyntax | `() => SyntaxConfig` | DslContext | Yes | Same |
| withTagNameConfig | `<T>(config: TagNameConfig, fn: () => T) => T` | Pass tagName via ParseOptions | Yes | Same |
| withCreateId | `<T>(createId: CreateId, fn: () => T) => T` | DslContext | Yes | Same |
| resetTokenIdSeed | `() => void` | DslContext.createId | Yes | Module-level id counter |
| createPipeBlockHandlers | `(names) => Record<string, TagHandler>` | createPipeHandlers | No | Redundant |
| createPipeRawHandlers | `(names) => Record<string, TagHandler>` | createPipeHandlers | No | Redundant |
| createPassthroughTags | `(names) => Record<string, TagHandler>` | createSimpleInlineHandlers | No | Implicit behavior |
| ParseOptions.mode | "render" | (remove) | No | Only one value |

## Migration Examples

### withSyntax -> DslContext

Before (deprecated):
```ts
import { withSyntax, parseRichText } from "yume-dsl-rich-text";

withSyntax(customSyntax, () => {
    const tokens = parseRichText("...", {handlers});
});
```

After:
```ts
import { createParser, createSyntax } from "yume-dsl-rich-text";

const dsl = createParser({syntax: createSyntax(customOverrides), handlers});
const tokens = dsl.parse("...");
```

### resetTokenIdSeed -> createEasyStableId

Before (deprecated):
```ts
import { resetTokenIdSeed, parseRichText } from "yume-dsl-rich-text";

resetTokenIdSeed();
const tokens = parseRichText("...", {handlers});
```

After:
```ts
import { createParser, createEasyStableId } from "yume-dsl-rich-text";

const dsl = createParser({handlers, createId: createEasyStableId()});
const tokens = dsl.parse("...");
```

### createPipeBlockHandlers -> createPipeHandlers

Before (deprecated):
```ts
import { createPipeBlockHandlers } from "yume-dsl-rich-text";
const handlers = createPipeBlockHandlers(["info", "warning"]);
```

After:
```ts
import { createPipeHandlers } from "yume-dsl-rich-text";
const handlers = createPipeHandlers({
    info: {block: true},
    warning: {block: true},
});
```

### createPassthroughTags -> createSimpleInlineHandlers

Before (deprecated):
```ts
import { createPassthroughTags } from "yume-dsl-rich-text";
const handlers = createPassthroughTags(["bold", "italic"]);
```

After:
```ts
import { createSimpleInlineHandlers } from "yume-dsl-rich-text";
const handlers = createSimpleInlineHandlers(["bold", "italic"]);
```
