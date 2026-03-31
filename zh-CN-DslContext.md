# DslContext
[导出一览](zh-CN-导出一览) | [源码位置追踪](zh-CN-源码位置追踪)

## 接口

```ts
interface DslContext {
    syntax: SyntaxConfig;
    createId?: CreateId;
}
```

为一个解析会话捆绑语法配置和 token ID 生成器。

## 何时需要？

### 编写自定义 handler
解析器将 ctx 作为最后一个参数传入。将其转发给工具函数：
```ts
link: {
    inline: (tokens, ctx) => {
        const args = parsePipeArgs(tokens, ctx);
        return {type: "link", url: args.text(0), value: args.materializedTailTokens(1)};
    },
}
```

### 在解析之外调用工具函数
手动构造：
```ts
const ctx: DslContext = {syntax: createSyntax(), createId: (draft) => `demo-${draft.type}`};
const args = parsePipeTextArgs("ts | Demo", ctx);
```

### 使用 createParser 且不需要自定义 handler
完全不需要考虑 DslContext。

### 不带 ctx 的旧 handler
仍然可以工作（JS 会忽略多余的参数），但管道分割和转义会回退到模块默认值。如果你切换到自定义语法，handler 会静默使用错误的分隔符。添加 ctx 只需修改一行代码。

## 解析顺序（内部）

当工具函数省略 ctx 时：
1. 构建工具函数：回退到 getSyntax()（模块默认值）
2. 转义工具函数：接受 DslContext、裸 SyntaxConfig 或 getSyntax()
3. createToken：接受 DslContext、裸 CreateId 或模块级别计数器

## 未来计划
ctx 将在未来的主版本中变为必需参数。
