# 贡献指南

感谢你对 yumeDSL 生态的贡献意愿！本指南涵盖 monorepo 中所有包的开发环境搭建、规范和流程。

[快速开始](zh-CN-快速开始) | [安全策略](zh-CN-安全策略)

---

## 生态系统

| 包 | 说明 |
|---|---|
| `yume-dsl-rich-text` | 核心 DSL 解析器库 -- 支持 inline、raw 和 block 标签解析，可插拔处理器 |
| `yume-dsl-token-walker` | Token 树遍历与变换工具（`walkTokens`、`mapTokens`） |
| `yume-dsl-markdown-it` | markdown-it 插件，用于在 Markdown 文档中嵌入 yumeDSL 标签 |
| `yume-dsl-shiki-highlight` | 基于 Shiki 的语法高亮插件，用于 raw 代码块 |

---

## 前置要求

- **Node.js** >= 18
- **pnpm**（推荐最新稳定版）
- **Git**

---

## 开始开发

```bash
# 克隆仓库
git clone https://github.com/anthropics/yumeDSL.git
cd yumeDSL

# 安装依赖
pnpm install

# 构建所有包
pnpm run build

# 运行完整测试套件
pnpm run test
```

---

## 开发流程

1. **从 `main` 创建功能分支**：
   ```bash
   git checkout -b feat/my-feature
   ```
2. **在相关包中进行修改**。
3. **运行 lint** 并修复所有错误：
   ```bash
   pnpm run lint
   ```
4. **运行验证**，确认没有破坏：
   ```bash
   pnpm run verify        # lint + 单元测试（常规变更）
   pnpm run verify:build  # lint + 测试 + 完整构建（影响构建的变更）
   ```
5. **提交**，遵循以下规范。
6. **向 `main` 发起 Pull Request**。

---

## 提交规范

本项目遵循 [Conventional Commits](https://www.conventionalcommits.org/)：

| 前缀 | 用途 |
|---|---|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 仅文档变更 |
| `test` | 添加或更新测试 |
| `refactor` | 既非修复 bug 也非新增功能的代码变更 |
| `chore` | 构建、CI 或工具链变更 |

**示例：**

```
feat: add walkTokens helper
fix: inline-close bug for dual-form tags
docs: update pipe parameter examples
refactor: consolidate buffer state into BufferState object
```

---

## 代码规范

- **禁止 `as any`** -- 绕过类型检查器的类型断言不会被接受。
- **避免 `any`** -- 优先使用 `unknown`、泛型或联合类型。仅在明确的库边界场景下，且穷尽了更窄类型方案后才可使用 `any`。
- **优先使用类型守卫** -- 使用 `typeof`、`in`、可辨识联合或自定义类型守卫函数，而非类型断言。
- **零运行时依赖** -- 核心 `yume-dsl-rich-text` 包必须保持无依赖。开发依赖（测试、构建）不受限制。
- **导出需有意识** -- 仅导出属于公开 API 的符号。内部辅助函数不应泄漏到 `index.ts`。

---

## 测试

- 所有新的解析器或 API 行为都必须有至少一个对应的测试。
- Golden/快照测试位于各包的测试目录中。
- 运行快速单元测试：
  ```bash
  pnpm run test:dsl
  ```
- 运行完整测试套件：
  ```bash
  pnpm run test
  ```
- **不要**在未清楚说明旧期望为何不正确的情况下修改现有测试期望。
- 添加新的标签形式、handler helper 或工具函数时，需同时包含正向和反向测试用例。

---

## 报告 Bug

请使用 GitHub 上的 [Bug 报告模板](https://github.com/anthropics/yumeDSL/issues/new?template=bug_report.md)，需包含：

- **最小复现** -- 能触发 bug 的最小输入
- **预期行为**与**实际行为**
- **Node.js 版本**和**操作系统**
- **包版本**（`package.json` 中的 `yume-dsl-rich-text` 版本）

---

## 建议新功能

请发起 [功能请求 Issue](https://github.com/anthropics/yumeDSL/issues/new?template=feature_request.md)，请：

- 在提出解决方案之前先描述**使用场景**
- 说明现有 API 或替代方案为何不足
- 如有可能，提供期望的 API 设计草案（函数签名、选项名称）

---

## 许可证

参与贡献即表示你同意你的贡献将在 [MIT 许可证](https://opensource.org/licenses/MIT) 下发布。

yumeDSL monorepo 中的所有包均在 MIT 许可证下发布。
