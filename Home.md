# yume-dsl-rich-text

Zero-dependency, single-pass rich-text DSL parser.
Text goes in, token tree comes out — what tags mean, how they render, which framework they live in is entirely up to you.

- **Not** a Markdown renderer, rich-text editor, or HTML pipeline
- **Is** a syntax-only token machine — you feed it rules, it returns structure; syntax tokens are fully swappable
- No regex backtracking — deterministic linear scan, runtime proportional to input length
- Inline / Raw / Block — three tag forms, fully swappable syntax tokens and tag-name rules; built-in escape sequences let any syntax token appear as literal text
- Malformed or unknown tags degrade to plain text — never throws, never corrupts surrounding content
- Framework-agnostic, DOM-free — runs in browsers, Node, Deno, Bun, game engines, or any JS runtime

**Use cases:**
game dialogue & visual novels, chat & comments (safe UGC with graceful degradation),
CMS & blogs, documentation pipelines, localization workflows

### [▶ Live Demo — DSL Fallback Museum](https://qwwq.org/blog/dsl-fallback-museum)

> **Version note:** if a tag supports both inline and block/raw forms, use `1.0.7+`.
> `createParser` partial-override fix requires `1.0.11+`.

## Ecosystem

| Package | Role |
|---|---|
| **`yume-dsl-rich-text`** | Parser core — text to token tree (this package) |
| [`yume-dsl-token-walker`](https://github.com/chiba233/yume-dsl-token-walker) | Interpreter — token tree to output nodes |
| [`yume-dsl-shiki-highlight`](https://github.com/chiba233/yume-dsl-shiki-highlight) | Syntax highlighting — tokens or TextMate grammar |
| [`yume-dsl-markdown-it`](https://github.com/chiba233/yume-dsl-markdown-it) | markdown-it plugin — DSL tags inside Markdown |

## Design Philosophy

- **No built-in tags.** Every tag's meaning is defined by the handler you register.
- **Handlers are the semantic layer.** A handler receives parsed tokens and returns a `TokenDraft`.
- **Rendering is not our job.** The parser produces a token tree; how you render it is entirely up to you.
- **Graceful degradation.** Unknown or unsupported tags never throw — they degrade silently.
- **Everything is configurable.** Syntax tokens, tag-name rules, nesting depth — override what you need.

## Pages

### English

| Page | Description |
|---|---|
| [[Getting Started]] | Install & quick start guide |
| [[DSL Syntax]] | Inline, Raw, Block forms; pipe parameters; escapes |
| [[API Reference]] | createParser, parseRichText, parseStructural, printStructural |
| [[Custom Syntax]] | Configuring syntax tokens & tag name characters |
| [[Handler Helpers]] | Bulk-register tags: createPipeHandlers, createSimple*, declareMultilineTags |
| [[ParseOptions]] | Full options reference |
| [[Token Structure]] | TextToken, strong typing, stable IDs |
| [[Writing Tag Handlers]] | Advanced manual handler writing |
| [[Exports]] | Complete export table |
| [[Source Position Tracking]] | trackPositions, baseOffset, tracker |
| [[Error Handling]] | onError, error codes, graceful degradation |
| [[Vue 3 Rendering]] | Drop-in recursive Vue 3 component |
| [[Deprecated API]] | Transitional APIs and migration |
| [[Changelog]] | Release history |
| [[Contributing]] | How to contribute |
| [[Security]] | Security policy |

### 中文

| 页面 | 说明 |
|---|---|
| [[快速开始]] | 安装与快速入门 |
| [[DSL 语法]] | Inline / Raw / Block 标签形式；管道参数；转义 |
| [[API 参考]] | createParser、parseRichText、parseStructural、printStructural |
| [[自定义语法]] | 语法符号配置与标签名字符规则 |
| [[处理器辅助函数]] | 批量注册标签 |
| [[ParseOptions 选项]] | 完整选项参考 |
| [[Token 结构]] | TextToken、强类型、稳定 ID |
| [[编写标签处理器]] | 进阶手写处理器 |
| [[导出一览]] | 完整导出表 |
| [[源码位置追踪]] | trackPositions、baseOffset、tracker |
| [[错误处理]] | onError、错误码、优雅降级 |
| [[Vue 3 渲染]] | 递归 Vue 3 渲染组件 |
| [[待弃用 API]] | 迁移过渡 API |
| [[更新日志]] | 版本历史 |
| [[贡献指南]] | 如何贡献 |
