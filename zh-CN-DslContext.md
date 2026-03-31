# DslContext

[导出一览](zh-CN-导出一览) | [源码位置追踪](zh-CN-源码位置追踪)

DslContext 是一个**很小的上下文对象**，把"当前用什么语法"和"怎么生成 token ID"打包在一起。
解析器在调用你的 handler 时会把它作为最后一个参数传进来——你只需要**原样转发给工具函数**就行。

---

## 它在哪里出现

```
createParser / parseRichText
        │
        │  解析时内部创建 DslContext
        │  { syntax, createId }
        │
        ▼
  你的 handler(tokens, ctx)        ← ctx 就是 DslContext
        │
        │  转发 ctx
        ▼
  parsePipeArgs(tokens, ctx)       ← 用 ctx.syntax 知道管道符是什么
  materializeTextTokens(tokens, ctx) ← 用 ctx.syntax 知道怎么反转义
  createTextToken(value, ctx)      ← 用 ctx.createId 生成 ID
```

---

## 接口

```ts
interface DslContext {
    syntax: SyntaxConfig;   // 当前生效的语法配置
    createId?: CreateId;    // token ID 生成器（可选）
}
```

就两个字段，很轻。

---

## 什么时候需要关心它

| 场景                                | 要做什么                                                        |
|-----------------------------------|-------------------------------------------------------------|
| **写 handler**（最常见）                | 把 `ctx` 原样转发给 `parsePipeArgs` 等工具函数就行                       |
| **在解析之外调工具函数**                    | 自己构造一个：`{ syntax: createSyntax(), createId: ... }`          |
| **用 createParser 且没有自定义 handler** | 完全不用管                                                       |
| **旧 handler 没接 ctx 参数**           | 能跑（JS 会忽略多余参数），但管道分割和转义会用模块默认值。换了自定义语法就会出问题——加一行 `ctx` 参数就好 |

### ctx 到底要不要写

ctx 由框架（解析器或 `createPipeHandlers`）**保证提供**，你不需要自己传——只需要决定**回调里要不要接收它**。

| 场景                                                                            | 要不要声明 ctx                                               |
|-------------------------------------------------------------------------------|---------------------------------------------------------|
| 回调里调了 `parsePipeArgs`、`materializeTextTokens`、`createTextToken` 等需要 ctx 的工具函数 | **要写** `(tokens, ctx) =>`                               |
| 回调里只做简单透传或运算，不调任何需要 ctx 的函数                                                   | **可以省略** `(args) =>`                                    |
| 用 `createPipeHandlers`，回调体内不需要 ctx                                            | **可以省略**——`createPipeHandlers` 在构造 PipeArgs 时已经用过 ctx 了 |

TypeScript 允许省略没用到的尾参数，所以省略 ctx 不会报错也不会影响运行。未来大版本会把 ctx 改为 required，但这只表示"框架保证提供"，不是"你必须声明"。

**并发安全提示：** 如果你的应用在并发异步请求中共享同一个模块实例（例如 SSR），建议始终声明 ctx 并显式传给所有工具函数调用。这样可以避免依赖模块级环境状态，确保每个请求使用独立的语法配置和 ID 生成器。

### 写 handler 时的标准写法

```ts
link: {
    inline: (tokens, ctx) => {
        const args = parsePipeArgs(tokens, ctx);  // ← 转发 ctx
        return {type: "link", url: args.text(0), value: args.materializedTailTokens(1)};
    },
}
```

### 在解析之外使用

```ts
const ctx: DslContext = {
    syntax: createSyntax(),
    createId: (draft) => `demo-${draft.type}`,
};
const args = parsePipeTextArgs("ts | Demo", ctx);
```

---

## 省略 ctx 时的兜底链

工具函数在没收到 ctx 时按以下优先级兜底：

1. **语法相关函数**（分割、转义等）→ `getSyntax()`（模块默认语法）
2. **createToken** → 模块级计数器 `rt-0, rt-1, ...`

只要你没改默认语法，不传 ctx 也不会出错。但**未来的大版本会把 ctx 变成必传参数**，建议现在就养成转发的习惯。
