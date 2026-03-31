# Exports
[DslContext](DslContext) | [Home](../Home)

Complete export reference. For detailed documentation of each export, follow the links to individual wiki pages.

## Core

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| parseRichText | `(text: string, options?: ParseOptions) => TextToken[]` | Parse DSL text into token tree | [API Reference](API-Reference) |
| stripRichText | `(text: string, options?: ParseOptions) => string` | Parse and flatten to plain text | [API Reference](API-Reference) |
| createParser | `(defaults: ParserBaseOptions) => Parser` | Reusable parser with pre-filled options | [API Reference](API-Reference) |
| parseStructural | `(text: string, options?: StructuralParseOptions) => StructuralNode[]` | Form-preserving structural tree | [API Reference](API-Reference) |
| printStructural | `(nodes: StructuralNode[], options?: PrintOptions) => string` | Serialize structural tree to DSL | [API Reference](API-Reference) |

## Configuration

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| DEFAULT_SYNTAX | `SyntaxInput` | Built-in syntax tokens | [Custom Syntax](Custom-Syntax) |
| createEasySyntax | `(overrides?: Partial<SyntaxInput>) => SyntaxConfig` | Auto-derivation builder | [Custom Syntax](Custom-Syntax) |
| createSyntax | `(overrides?: Partial<SyntaxInput>) => SyntaxConfig` | Plain merge builder | [Custom Syntax](Custom-Syntax) |
| DEFAULT_TAG_NAME | `TagNameConfig` | Built-in tag name rules | [Custom Tag Name Characters](Custom-Tag-Name-Characters) |
| createTagNameConfig | `(overrides?: Partial<TagNameConfig>) => TagNameConfig` | Tag name config builder | [Custom Tag Name Characters](Custom-Tag-Name-Characters) |
| createEasyStableId | `(options?: EasyStableIdOptions) => CreateId` | Content-based stable IDs | [Stable Token IDs](Stable-Token-IDs) |

## Handler Helpers

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| createPipeHandlers | `(definitions: Record<string, PipeHandlerDefinition>) => Record<string, TagHandler>` | Pipe-aware multi-form builder | [Handler Helpers](Handler-Helpers) |
| createSimpleInlineHandlers | `(names: string[]) => Record<string, TagHandler>` | Bulk inline handlers | [Handler Helpers](Handler-Helpers) |
| createSimpleBlockHandlers | `(names: string[]) => Record<string, TagHandler>` | Bulk block handlers | [Handler Helpers](Handler-Helpers) |
| createSimpleRawHandlers | `(names: string[]) => Record<string, TagHandler>` | Bulk raw handlers | [Handler Helpers](Handler-Helpers) |
| declareMultilineTags | `(names: string[]) => BlockTagInput[]` | Declare multiline normalization | [Handler Helpers](Handler-Helpers) |

## Handler Utilities

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| parsePipeArgs | `(tokens: TextToken[], ctx?: DslContext) => PipeArgs` | Split tokens by pipe | [Handler Utilities](Handler-Utilities) |
| parsePipeTextArgs | `(text: string, ctx?: DslContext) => PipeArgs` | Split text by pipe | [Handler Utilities](Handler-Utilities) |
| parsePipeTextList | `(text: string, ctx?: DslContext) => string[]` | Split text to string array | [Handler Utilities](Handler-Utilities) |
| extractText | `(tokens?: TextToken[]) => string` | Recursive plain text extraction | [Handler Utilities](Handler-Utilities) |
| createTextToken | `(value: string, ctx?: DslContext) => TextToken` | Create text leaf token | [Handler Utilities](Handler-Utilities) |
| splitTokensByPipe | `(tokens: TextToken[], ctx?: DslContext) => TextToken[][]` | Raw pipe split | [Handler Utilities](Handler-Utilities) |
| materializeTextTokens | `(tokens: TextToken[], ctx?: DslContext) => TextToken[]` | Unescape text leaves | [Handler Utilities](Handler-Utilities) |
| unescapeInline | `(str: string, ctx?: DslContext) => string` | Unescape a string | [Handler Utilities](Handler-Utilities) |
| readEscapedSequence | `(text: string, i: number, ctx?: DslContext) => [string \| null, number]` | Escape scanner | [Handler Utilities](Handler-Utilities) |
| createToken | `(draft: TokenDraft, position?: SourceSpan, ctx?: DslContext) => TextToken` | Build token from draft | [Handler Utilities](Handler-Utilities) |

## Token Traversal

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| walkTokens | `(tokens: TextToken[], visitor: WalkVisitor) => void` | Pre-order read-only visitor | [Token Traversal](Token-Traversal) |
| mapTokens | `(tokens: TextToken[], visitor: MapVisitor) => TextToken[]` | Post-order immutable transform | [Token Traversal](Token-Traversal) |

## Position Tracking

| Export | Signature | Description | Details |
|--------|-----------|-------------|---------|
| buildPositionTracker | `(text: string) => PositionTracker` | Build line-offset table | [Source Position Tracking](Source-Position-Tracking) |

## Types

| Type | Description | Details |
|------|-------------|---------|
| TextToken | Core token node with type, value, id, and optional position | [Token Structure](Token-Structure) |
| TokenDraft | Partial token used as input to createToken | [Handler Utilities](Handler-Utilities) |
| CreateId | `(draft: TokenDraft) => string` -- ID factory function | [Stable Token IDs](Stable-Token-IDs) |
| DslContext | Syntax config + createId bundle for a parse session | [DslContext](DslContext) |
| TagHandler | Handler object with optional inline, block, raw methods | [Writing Tag Handlers](Writing-Tag-Handlers) |
| TagForm | `"inline" \| "block" \| "raw"` -- tag usage form | [DSL Syntax](DSL-Syntax) |
| ParseOptions | Options for parseRichText including handlers, syntax, tracking | [ParseOptions](ParseOptions) |
| ParserBaseOptions | Options for createParser (superset of ParseOptions defaults) | [API Reference](API-Reference) |
| StructuralParseOptions | Options for parseStructural | [API Reference](API-Reference) |
| Parser | Object returned by createParser with parse/strip/structural methods | [API Reference](API-Reference) |
| SyntaxInput | Input shape for createSyntax / createEasySyntax | [Custom Syntax](Custom-Syntax) |
| SyntaxConfig | Fully resolved syntax configuration (read-only) | [Custom Syntax](Custom-Syntax) |
| TagNameConfig | Rules for valid tag name characters | [Custom Tag Name Characters](Custom-Tag-Name-Characters) |
| BlockTagInput | Input shape for declareMultilineTags | [Handler Helpers](Handler-Helpers) |
| BlockTagLookup | Resolved block tag lookup table | [Handler Helpers](Handler-Helpers) |
| MultilineForm | `"block" \| "raw"` -- multiline tag forms | [Handler Helpers](Handler-Helpers) |
| ErrorCode | Union of all error code strings | [Error Handling](Error-Handling) |
| ParseError | Error object with code, message, line, column, snippet | [Error Handling](Error-Handling) |
| StructuralNode | Node in the structural parse tree | [API Reference](API-Reference) |
| SourcePosition | `{offset, line, column}` -- single point in source | [Source Position Tracking](Source-Position-Tracking) |
| SourceSpan | `{start, end}` -- range covering a token | [Source Position Tracking](Source-Position-Tracking) |
| PositionTracker | Object with resolve(offset) for offset-to-position mapping | [Source Position Tracking](Source-Position-Tracking) |
| PipeArgs | Parsed pipe-separated arguments with text/token accessors | [Handler Utilities](Handler-Utilities) |
| PipeHandlerDefinition | Per-tag definition for createPipeHandlers | [Handler Helpers](Handler-Helpers) |
| EasyStableIdOptions | Options for createEasyStableId | [Stable Token IDs](Stable-Token-IDs) |
| PrintOptions | Options for printStructural | [API Reference](API-Reference) |
| TokenVisitContext | `{parent, depth, index}` -- context passed to walk/map visitors | [Token Traversal](Token-Traversal) |
| WalkVisitor | Visitor type for walkTokens (function or record) | [Token Traversal](Token-Traversal) |
| MapVisitor | Visitor type for mapTokens | [Token Traversal](Token-Traversal) |
