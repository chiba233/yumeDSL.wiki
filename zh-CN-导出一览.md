# 导出一览

[DslContext](zh-CN-DslContext) | [首页](Home)

完整导出参考。各导出的详细文档请点击链接前往对应 wiki 页面。

## 核心

| 导出                       | 签名                                                                                                                                   | 说明                      | 详情                     |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-------------------------|------------------------|
| parseRichText            | `(text: string, options?: ParseOptions) => TextToken[]`                                                                              | 将 DSL 文本解析为 token 树     | [API 参考](zh-CN-API-参考) |
| stripRichText            | `(text: string, options?: ParseOptions) => string`                                                                                   | 解析并展平为纯文本               | [API 参考](zh-CN-API-参考) |
| createParser             | `(defaults: ParseOptions) => Parser`                                                                                                 | 带有预填选项的可复用解析器           | [API 参考](zh-CN-API-参考) |
| parseStructural          | `(text: string, options?: StructuralParseOptions) => StructuralNode[]`                                                               | 保留形式的结构化树               | [API 参考](zh-CN-API-参考) |
| printStructural          | `(nodes: StructuralNode[], options?: PrintOptions) => string`                                                                        | 将结构化树序列化为 DSL           | [API 参考](zh-CN-API-参考) |
| buildZones               | `(nodes: readonly StructuralNode[]) => Zone[]`                                                                                       | 将结构化节点分组为连续 zone        | [API 参考](zh-CN-API-参考) |

## 增量解析

> 🚨 实验性接口：
> `parseIncremental`、`updateIncremental`、`tryUpdateIncremental`、`createIncrementalSession`
> 在小版本中可能出现 breaking change。
> 生产接入请固定版本，并以 [增量解析](zh-CN-增量解析) 页的版本用法说明为准。

| 导出                     | 签名                                                                                                                                   | 说明                      | 详情                 |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-------------------------|--------------------|
| parseIncremental         | `(source: string, options?: IncrementalParseOptions) => IncrementalDocument`                                                         | 构建增量 structural 快照      | [增量解析](zh-CN-增量解析) |
| updateIncremental        | `(doc: IncrementalDocument, edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions, __internalObserver?: (mode: "incremental" \| "internal-full-rebuild") => void) => IncrementalDocument`     | 对快照应用一次 edit 并增量更新      | [增量解析](zh-CN-增量解析) |
| tryUpdateIncremental     | `(doc: IncrementalDocument, edit: IncrementalEdit, newSource: string, options?: IncrementalParseOptions, __internalObserver?: (mode: "incremental" \| "internal-full-rebuild") => void) => IncrementalUpdateResult` | 无异常的增量更新（返回 ok/error）   | [增量解析](zh-CN-增量解析) |
| createIncrementalSession | `(source: string, options?: IncrementalParseOptions, sessionOptions?: IncrementalSessionOptions) => IncrementalSession`              | 会话级增量 API（自动回退 + 自适应策略） | [增量解析](zh-CN-增量解析) |

## 配置

| 导出                  | 签名                                                      | 说明         | 详情                               |
|---------------------|---------------------------------------------------------|------------|----------------------------------|
| DEFAULT_SYNTAX      | `SyntaxInput`                                           | 内置语法 token | [自定义语法](zh-CN-自定义语法)             |
| createEasySyntax    | `(overrides?: Partial<SyntaxInput>) => SyntaxConfig`    | 自动派生构建器    | [自定义语法](zh-CN-自定义语法)             |
| createSyntax        | `(overrides?: Partial<SyntaxInput>) => SyntaxConfig`    | 纯合并构建器     | [自定义语法](zh-CN-自定义语法)             |
| DEFAULT_TAG_NAME    | `TagNameConfig`                                         | 内置标签名规则    | [自定义标签名字符](zh-CN-自定义标签名字符)       |
| createTagNameConfig | `(overrides?: Partial<TagNameConfig>) => TagNameConfig` | 标签名配置构建器   | [自定义标签名字符](zh-CN-自定义标签名字符)       |
| createEasyStableId  | `(options?: EasyStableIdOptions) => CreateId`           | 基于内容的稳定 ID | [稳定 Token ID](zh-CN-稳定-Token-ID) |

## Handler 辅助函数

| 导出                         | 签名                                                                                   | 说明                | 详情                       |
|----------------------------|--------------------------------------------------------------------------------------|-------------------|--------------------------|
| createPipeHandlers         | `(definitions: Record<string, PipeHandlerDefinition>) => Record<string, TagHandler>` | 管道感知的多形式构建器       | [处理器辅助函数](zh-CN-处理器辅助函数) |
| createSimpleInlineHandlers | `(names: string[]) => Record<string, TagHandler>`                                    | 批量 inline handler | [处理器辅助函数](zh-CN-处理器辅助函数) |
| createSimpleBlockHandlers  | `(names: string[]) => Record<string, TagHandler>`                                    | 批量 block handler  | [处理器辅助函数](zh-CN-处理器辅助函数) |
| createSimpleRawHandlers    | `(names: string[]) => Record<string, TagHandler>`                                    | 批量 raw handler    | [处理器辅助函数](zh-CN-处理器辅助函数) |
| declareMultilineTags       | `(names: BlockTagInput[]) => BlockTagInput[]`                                        | 声明多行规范化           | [处理器辅助函数](zh-CN-处理器辅助函数) |

## Handler 工具函数

| 导出                    | 签名                                                                                        | 说明               | 详情                             |
|-----------------------|-------------------------------------------------------------------------------------------|------------------|--------------------------------|
| parsePipeArgs         | `(tokens: TextToken[], ctx?: DslContext) => PipeArgs`                                     | 按管道分割 token      | [处理器工具函数](zh-CN-处理器工具函数)       |
| parsePipeTextArgs     | `(text: string, ctx?: DslContext) => PipeArgs`                                            | 按管道分割文本          | [处理器工具函数](zh-CN-处理器工具函数)       |
| parsePipeTextList     | `(text: string, ctx?: DslContext) => string[]`                                            | 分割文本为字符串数组       | [处理器工具函数](zh-CN-处理器工具函数)       |
| extractText           | `(tokens?: TextToken[]) => string`                                                        | 递归纯文本提取          | [处理器工具函数](zh-CN-处理器工具函数)       |
| createTextToken       | `(value: string, ctx?: DslContext) => TextToken`                                          | 创建文本叶 token      | [处理器工具函数](zh-CN-处理器工具函数)       |
| splitTokensByPipe     | `(tokens: TextToken[], ctx?: DslContext) => TextToken[][]`                                | 原始管道分割           | [处理器工具函数](zh-CN-处理器工具函数)       |
| materializeTextTokens | `(tokens: TextToken[], ctx?: DslContext) => TextToken[]`                                  | 反转义文本叶节点         | [处理器工具函数](zh-CN-处理器工具函数)       |
| unescapeInline        | `(str: string, ctx?: DslContext \| SyntaxConfig) => string`                               | 反转义字符串           | [处理器工具函数](zh-CN-处理器工具函数)       |
| readEscapedSequence   | `(text: string, i: number, ctx?: DslContext \| SyntaxConfig) => [string \| null, number]` | 转义扫描器            | [处理器工具函数](zh-CN-处理器工具函数)       |
| createToken           | `(token: TokenDraft, position?: SourceSpan, ctx?: DslContext \| CreateId) => TextToken`   | 从 draft 构建 token | [处理器工具函数](zh-CN-处理器工具函数)       |
| createTokenGuard      | `<TMap>() => (token, type) => token is NarrowToken`                                       | 类型收窄守卫工厂         | [Token 结构](zh-CN-Token-结构#强类型) |

## Token 遍历

| 导出         | 签名                                                          | 说明      | 详情                         |
|------------|-------------------------------------------------------------|---------|----------------------------|
| walkTokens | `(tokens: TextToken[], visitor: WalkVisitor) => void`       | 前序只读访问器 | [Token 遍历](zh-CN-Token-遍历) |
| mapTokens  | `(tokens: TextToken[], visitor: MapVisitor) => TextToken[]` | 后序不可变变换 | [Token 遍历](zh-CN-Token-遍历) |

## 位置追踪

| 导出                   | 签名                                  | 说明     | 详情                     |
|----------------------|-------------------------------------|--------|------------------------|
| buildPositionTracker | `(text: string) => PositionTracker` | 构建行偏移表 | [源码位置追踪](zh-CN-源码位置追踪) |

## 类型

### Token

| 类型             | 说明                                                        | 详情                         |
|----------------|-----------------------------------------------------------|----------------------------|
| TextToken      | 核心 token 节点——`type`、`value`、`id`、可选 `position`            | [Token 结构](zh-CN-Token-结构) |
| TokenDraft     | handler 返回类型——`type`、`value` + 额外字段                       | [Token 结构](zh-CN-Token-结构) |
| StructuralNode | 保留形式的节点（inline / raw / block / text / escape / separator） | [API 参考](zh-CN-API-参考)     |
| Zone           | 带源码偏移量的连续结构化节点分组                                          | [API 参考](zh-CN-API-参考)     |

### 增量解析

| 类型                               | 说明                                                                  | 详情                 |
|----------------------------------|---------------------------------------------------------------------|--------------------|
| IncrementalDocument              | structural 增量快照（`source`/`tree`/`zones`）                            | [增量解析](zh-CN-增量解析) |
| IncrementalEdit                  | `updateIncremental` 的单次编辑描述符                                        | [增量解析](zh-CN-增量解析) |
| IncrementalParseOptions          | 不含 `trackPositions` 的 `StructuralParseOptions`                      | [增量解析](zh-CN-增量解析) |
| IncrementalUpdateErrorCode       | 增量更新错误码字符串联合类型                                                      | [增量解析](zh-CN-增量解析) |
| IncrementalUpdateError           | 增量更新错误对象（`Error` + `code`）                                          | [增量解析](zh-CN-增量解析) |
| IncrementalUpdateResult          | `tryUpdateIncremental` 的返回值（`{ok:true,value}` / `{ok:false,error}`） | [增量解析](zh-CN-增量解析) |
| IncrementalSession               | 会话接口（`getDocument` / `applyEdit` / `rebuild`）                       | [增量解析](zh-CN-增量解析) |
| IncrementalSessionOptions        | `createIncrementalSession` 的自适应策略配置                                 | [增量解析](zh-CN-增量解析) |
| IncrementalSessionApplyMode      | `"incremental" \| "full-fallback"`                                  | [增量解析](zh-CN-增量解析) |
| IncrementalSessionApplyResult    | `session.applyEdit(...)` 的安全返回结果                                    | [增量解析](zh-CN-增量解析) |
| IncrementalSessionFallbackReason | 全量回退原因联合类型                                                          | [增量解析](zh-CN-增量解析) |
| IncrementalSessionStrategy       | `"auto" \| "incremental-only" \| "full-only"`                       | [增量解析](zh-CN-增量解析) |

### 类型收窄

| 类型               | 说明                                                       | 详情                             |
|------------------|----------------------------------------------------------|--------------------------------|
| NarrowToken      | `TextToken & { type: TType } & TExtra` —— 收窄后的 token 类型  | [Token 结构](zh-CN-Token-结构#强类型) |
| NarrowDraft      | `TokenDraft & { type: TType } & TExtra` —— 收窄后的 draft 类型 | [Token 结构](zh-CN-Token-结构#强类型) |
| NarrowTokenUnion | 从 token map 生成的 `NarrowToken` 联合类型                       | [Token 结构](zh-CN-Token-结构#强类型) |

### 解析器与选项

| 类型                     | 说明                                                         | 详情                                       |
|------------------------|------------------------------------------------------------|------------------------------------------|
| Parser                 | `createParser` 返回的对象——`parse`、`strip`、`structural`、`print` | [API 参考](zh-CN-API-参考)                   |
| ParseOptions           | `parseRichText` 的选项——handlers、syntax、tracking 等            | [ParseOptions 选项](zh-CN-ParseOptions-选项) |
| ParserBaseOptions      | `ParseOptions` 和 `StructuralParseOptions` 的共享基类            | [API 参考](zh-CN-API-参考)                   |
| StructuralParseOptions | `parseStructural` 的选项                                      | [API 参考](zh-CN-API-参考)                   |
| PrintOptions           | `printStructural` / `parser.print` 的选项                     | [API 参考](zh-CN-API-参考)                   |
| DslContext             | 解析会话的语法配置 + createId 捆绑                                    | [DslContext](zh-CN-DslContext)           |

### 处理器

| 类型                    | 说明                                                   | 详情                       |
|-----------------------|------------------------------------------------------|--------------------------|
| TagHandler            | 带有可选 `inline`、`block`、`raw` 方法的 handler 对象           | [编写标签处理器](zh-CN-编写标签处理器) |
| TagForm               | `"inline" \| "block" \| "raw"`                       | [DSL 语法](zh-CN-DSL-语法)   |
| PipeArgs              | 带文本/token 访问器的已解析管道分隔参数                              | [处理器工具函数](zh-CN-处理器工具函数) |
| PipeHandlerDefinition | `createPipeHandlers` 的每标签定义                          | [处理器辅助函数](zh-CN-处理器辅助函数) |
| BlockTagInput         | `declareMultilineTags` 的输入形状                         | [处理器辅助函数](zh-CN-处理器辅助函数) |
| BlockTagLookup        | 已解析的 block 标签查找表                                     | [处理器辅助函数](zh-CN-处理器辅助函数) |
| MultilineForm         | `"inline" \| "raw" \| "block"` —— 多行标签形式（TagForm 别名） | [处理器辅助函数](zh-CN-处理器辅助函数) |

### 语法与配置

| 类型                  | 说明                                         | 详情                               |
|---------------------|--------------------------------------------|----------------------------------|
| SyntaxInput         | `createSyntax` / `createEasySyntax` 的输入形状  | [自定义语法](zh-CN-自定义语法)             |
| SyntaxConfig        | 完全解析的语法配置（只读）                              | [自定义语法](zh-CN-自定义语法)             |
| TagNameConfig       | 有效标签名字符规则                                  | [自定义标签名字符](zh-CN-自定义标签名字符)       |
| CreateId            | `(draft: TokenDraft) => string` —— ID 工厂函数 | [稳定 Token ID](zh-CN-稳定-Token-ID) |
| EasyStableIdOptions | `createEasyStableId` 的选项                   | [稳定 Token ID](zh-CN-稳定-Token-ID) |

### 位置追踪

| 类型              | 说明                                  | 详情                     |
|-----------------|-------------------------------------|------------------------|
| SourcePosition  | `{offset, line, column}` —— 源码中的单个点 | [源码位置追踪](zh-CN-源码位置追踪) |
| SourceSpan      | `{start, end}` —— 覆盖一个 token 的范围    | [源码位置追踪](zh-CN-源码位置追踪) |
| PositionTracker | 带 `resolve(offset)` 的对象，用于偏移量到位置的映射 | [源码位置追踪](zh-CN-源码位置追踪) |

### Token 遍历

| 类型                | 说明                                            | 详情                         |
|-------------------|-----------------------------------------------|----------------------------|
| TokenVisitContext | `{parent, depth, index}` —— 传递给 walk/map 的上下文 | [Token 遍历](zh-CN-Token-遍历) |
| WalkVisitor       | `walkTokens` 的访问器类型（函数或 record）               | [Token 遍历](zh-CN-Token-遍历) |
| MapVisitor        | `mapTokens` 的访问器类型                            | [Token 遍历](zh-CN-Token-遍历) |

### 错误

| 类型         | 说明                                               | 详情                 |
|------------|--------------------------------------------------|--------------------|
| ErrorCode  | 所有错误码字符串的联合类型                                    | [错误处理](zh-CN-错误处理) |
| ParseError | 错误对象——`code`、`message`、`line`、`column`、`snippet` | [错误处理](zh-CN-错误处理) |
