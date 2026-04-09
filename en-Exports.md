# Exports
[DslContext](en-DslContext) | [Home](Home)

Complete export reference. For detailed documentation of each export, follow the links to individual wiki pages.

## Core

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| parseRichText | `(text: string, options?: ParseOptions) => TextToken[]` | Parse DSL text into token tree | [API Reference](en-API-Reference) |
| stripRichText | `(text: string, options?: ParseOptions) => string` | Parse and flatten to plain text | [API Reference](en-API-Reference) |
| createParser | `(defaults: ParseOptions) => Parser` | Reusable parser with pre-filled options | [API Reference](en-API-Reference) |
| parseStructural | `(text: string, options?: StructuralParseOptions) => StructuralNode[]` | Form-preserving structural tree | [API Reference](en-API-Reference) |
| printStructural | `(nodes: StructuralNode[], options?: PrintOptions) => string` | Serialize structural tree to DSL | [API Reference](en-API-Reference) |
| buildZones | `(nodes: readonly StructuralNode[]) => Zone[]` | Group structural nodes into contiguous zones | [API Reference](en-API-Reference) |

## Incremental Parsing

> 🚨 Experimental surface:
> `parseIncremental`, `updateIncremental`, `tryUpdateIncremental`, and `createIncrementalSession`
> may introduce breaking changes in minor releases.
> Always pin version and follow the versioned usage notes in [Incremental Parsing](en-Incremental-Parsing).

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| parseIncremental | `(source: string, options?: IncrementalParseOptions) => IncrementalDocument` | Build an incremental structural snapshot | [Incremental Parsing](en-Incremental-Parsing) |
| updateIncremental | `(doc: IncrementalDocument, edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions, __internalObserver?: (mode: "incremental" \| "internal-full-rebuild") => void) => IncrementalDocument` | Incrementally update a snapshot with one edit | [Incremental Parsing](en-Incremental-Parsing) |
| tryUpdateIncremental | `(doc: IncrementalDocument, edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions, __internalObserver?: (mode: "incremental" \| "internal-full-rebuild") => void) => IncrementalUpdateResult` | Exception-free incremental update (`ok`/`error`) | [Incremental Parsing](en-Incremental-Parsing) |
| createIncrementalSession | `(source: string, options?: IncrementalParseOptions, sessionOptions?: IncrementalSessionOptions) => IncrementalSession` | Session-level incremental API with auto fallback and adaptive strategy | [Incremental Parsing](en-Incremental-Parsing) |

## Configuration

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| DEFAULT_SYNTAX | `SyntaxInput` | Built-in syntax tokens | [Custom Syntax](en-Custom-Syntax) |
| createEasySyntax | `(overrides?: Partial<SyntaxInput>) => SyntaxConfig` | Auto-derivation builder | [Custom Syntax](en-Custom-Syntax) |
| createSyntax | `(overrides?: Partial<SyntaxInput>) => SyntaxConfig` | Plain merge builder | [Custom Syntax](en-Custom-Syntax) |
| DEFAULT_TAG_NAME | `TagNameConfig` | Built-in tag name rules | [Custom Tag Name Characters](en-Custom-Tag-Name-Characters) |
| createTagNameConfig | `(overrides?: Partial<TagNameConfig>) => TagNameConfig` | Tag name config builder | [Custom Tag Name Characters](en-Custom-Tag-Name-Characters) |
| createEasyStableId | `(options?: EasyStableIdOptions) => CreateId` | Content-based stable IDs | [Stable Token IDs](en-Stable-Token-IDs) |

## Handler Helpers

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| createPipeHandlers | `(definitions: Record<string, PipeHandlerDefinition>) => Record<string, TagHandler>` | Pipe-aware multi-form builder | [Handler Helpers](en-Handler-Helpers) |
| createSimpleInlineHandlers | `(names: string[]) => Record<string, TagHandler>` | Bulk inline handlers | [Handler Helpers](en-Handler-Helpers) |
| createSimpleBlockHandlers | `(names: string[]) => Record<string, TagHandler>` | Bulk block handlers | [Handler Helpers](en-Handler-Helpers) |
| createSimpleRawHandlers | `(names: string[]) => Record<string, TagHandler>` | Bulk raw handlers | [Handler Helpers](en-Handler-Helpers) |
| declareMultilineTags | `(names: BlockTagInput[]) => BlockTagInput[]` | Declare multiline normalization | [Handler Helpers](en-Handler-Helpers) |

## Handler Utilities

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| parsePipeArgs | `(tokens: TextToken[], ctx?: DslContext) => PipeArgs` | Split tokens by pipe | [Handler Utilities](en-Handler-Utilities) |
| parsePipeTextArgs | `(text: string, ctx?: DslContext) => PipeArgs` | Split text by pipe | [Handler Utilities](en-Handler-Utilities) |
| parsePipeTextList | `(text: string, ctx?: DslContext) => string[]` | Split text to string array | [Handler Utilities](en-Handler-Utilities) |
| extractText | `(tokens?: TextToken[]) => string` | Recursive plain text extraction | [Handler Utilities](en-Handler-Utilities) |
| createTextToken | `(value: string, ctx?: DslContext) => TextToken` | Create text leaf token | [Handler Utilities](en-Handler-Utilities) |
| splitTokensByPipe | `(tokens: TextToken[], ctx?: DslContext) => TextToken[][]` | Raw pipe split | [Handler Utilities](en-Handler-Utilities) |
| materializeTextTokens | `(tokens: TextToken[], ctx?: DslContext) => TextToken[]` | Unescape text leaves | [Handler Utilities](en-Handler-Utilities) |
| unescapeInline | `(str: string, ctx?: DslContext \| SyntaxConfig) => string` | Unescape a string | [Handler Utilities](en-Handler-Utilities) |
| readEscapedSequence | `(text: string, i: number, ctx?: DslContext \| SyntaxConfig) => [string \| null, number]` | Escape scanner | [Handler Utilities](en-Handler-Utilities) |
| createToken | `(token: TokenDraft, position?: SourceSpan, ctx?: DslContext \| CreateId) => TextToken` | Build token from draft | [Handler Utilities](en-Handler-Utilities) |
| createTokenGuard | `<TMap>() => (token, type) => token is NarrowToken` | Type-narrowing guard factory | [Token Structure](en-Token-Structure#strong-typing) |

## Token Traversal

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| walkTokens | `(tokens: TextToken[], visitor: WalkVisitor) => void` | Pre-order read-only visitor | [Token Traversal](en-Token-Traversal) |
| mapTokens | `(tokens: TextToken[], visitor: MapVisitor) => TextToken[]` | Post-order immutable transform | [Token Traversal](en-Token-Traversal) |

## Position Tracking

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| buildPositionTracker | `(text: string) => PositionTracker` | Build line-offset table | [Source Position Tracking](en-Source-Position-Tracking) |

## Types

### Token

| Type | Description | Details |
|------|-------------|---------|
| TextToken | Core token node — `type`, `value`, `id`, optional `position` | [Token Structure](en-Token-Structure) |
| TokenDraft | Handler return type — `type`, `value`, plus extra fields | [Token Structure](en-Token-Structure) |
| StructuralNode | Form-preserving node (inline / raw / block / text / escape / separator) | [API Reference](en-API-Reference) |
| Zone | Contiguous group of structural nodes with source offsets | [API Reference](en-API-Reference) |

### Incremental Parsing

| Type | Description | Details |
|------|-------------|---------|
| IncrementalDocument | Cached structural snapshot (`source`, `tree`, `zones`) | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalEdit | Single edit descriptor for `updateIncremental` | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalParseOptions | `StructuralParseOptions` without `trackPositions` | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalUpdateErrorCode | Error code union for incremental update validation | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalUpdateError | Incremental update error object (`Error` + `code`) | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalUpdateResult | Return type of `tryUpdateIncremental` (`{ok:true,value}` / `{ok:false,error}`) | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalSession | Session interface (`getDocument` / `applyEdit` / `rebuild`) | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalSessionOptions | Adaptive strategy options for `createIncrementalSession` | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalSessionApplyMode | `"incremental" \| "full-fallback"` | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalSessionApplyResult | Safe result of `session.applyEdit(...)` | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalSessionFallbackReason | Fallback reason union for full rebuild path | [Incremental Parsing](en-Incremental-Parsing) |
| IncrementalSessionStrategy | `"auto" \| "incremental-only" \| "full-only"` | [Incremental Parsing](en-Incremental-Parsing) |

### Type Narrowing

| Type | Description | Details |
|------|-------------|---------|
| NarrowToken | `TextToken & { type: TType } & TExtra` — narrowed token type | [Token Structure](en-Token-Structure#strong-typing) |
| NarrowDraft | `TokenDraft & { type: TType } & TExtra` — narrowed draft type | [Token Structure](en-Token-Structure#strong-typing) |
| NarrowTokenUnion | Union of `NarrowToken` from a token map | [Token Structure](en-Token-Structure#strong-typing) |

### Parser & Options

| Type | Description | Details |
|------|-------------|---------|
| Parser | Object returned by `createParser` — `parse`, `strip`, `structural`, `print` | [API Reference](en-API-Reference) |
| ParseOptions | Options for `parseRichText` — handlers, syntax, tracking, etc. | [ParseOptions](en-ParseOptions) |
| ParserBaseOptions | Shared base for `ParseOptions` and `StructuralParseOptions` | [API Reference](en-API-Reference) |
| StructuralParseOptions | Options for `parseStructural` | [API Reference](en-API-Reference) |
| PrintOptions | Options for `printStructural` / `parser.print` | [API Reference](en-API-Reference) |
| DslContext | Syntax config + createId bundle for a parse session | [DslContext](en-DslContext) |

### Handlers

| Type | Description | Details |
|------|-------------|---------|
| TagHandler | Handler with optional `inline`, `block`, `raw` methods | [Writing Tag Handlers](en-Writing-Tag-Handlers) |
| TagForm | `"inline" \| "block" \| "raw"` | [DSL Syntax](en-DSL-Syntax) |
| PipeArgs | Parsed pipe-separated arguments with text/token accessors | [Handler Utilities](en-Handler-Utilities) |
| PipeHandlerDefinition | Per-tag definition for `createPipeHandlers` | [Handler Helpers](en-Handler-Helpers) |
| BlockTagInput | Input shape for `declareMultilineTags` | [Handler Helpers](en-Handler-Helpers) |
| BlockTagLookup | Resolved block tag lookup table | [Handler Helpers](en-Handler-Helpers) |
| MultilineForm | `"inline" \| "raw" \| "block"` — multiline tag forms (alias of TagForm) | [Handler Helpers](en-Handler-Helpers) |

### Syntax & Configuration

| Type | Description | Details |
|------|-------------|---------|
| SyntaxInput | Input shape for `createSyntax` / `createEasySyntax` | [Custom Syntax](en-Custom-Syntax) |
| SyntaxConfig | Fully resolved syntax configuration (read-only) | [Custom Syntax](en-Custom-Syntax) |
| TagNameConfig | Rules for valid tag name characters | [Custom Tag Name Characters](en-Custom-Tag-Name-Characters) |
| CreateId | `(draft: TokenDraft) => string` — ID factory function | [Stable Token IDs](en-Stable-Token-IDs) |
| EasyStableIdOptions | Options for `createEasyStableId` | [Stable Token IDs](en-Stable-Token-IDs) |

### Position Tracking

| Type | Description | Details |
|------|-------------|---------|
| SourcePosition | `{offset, line, column}` — single point in source | [Source Position Tracking](en-Source-Position-Tracking) |
| SourceSpan | `{start, end}` — range covering a token | [Source Position Tracking](en-Source-Position-Tracking) |
| PositionTracker | Object with `resolve(offset)` for offset-to-position mapping | [Source Position Tracking](en-Source-Position-Tracking) |

### Token Traversal

| Type | Description | Details |
|------|-------------|---------|
| TokenVisitContext | `{parent, depth, index}` — context passed to walk/map visitors | [Token Traversal](en-Token-Traversal) |
| WalkVisitor | Visitor type for `walkTokens` (function or record) | [Token Traversal](en-Token-Traversal) |
| MapVisitor | Visitor type for `mapTokens` | [Token Traversal](en-Token-Traversal) |

### Errors

| Type | Description | Details |
|------|-------------|---------|
| ErrorCode | Union of all error code strings | [Error Handling](en-Error-Handling) |
| ParseError | Error object — `code`, `message`, `line`, `column`, `snippet` | [Error Handling](en-Error-Handling) |
