# Contributing

Thank you for your interest in contributing to the yumeDSL ecosystem! This guide covers the development setup, conventions, and process for all packages in the monorepo.

[Getting Started](en-Getting-Started) | [Security](en-Security)

---

## Ecosystem

| Package | Description |
|---|---|
| `yume-dsl-rich-text` | Core DSL parser library -- inline, raw, and block tag parsing with pluggable handlers |
| `yume-dsl-token-walker` | Token tree traversal and transformation utilities (`walkTokens`, `mapTokens`) |
| `yume-dsl-markdown-it` | markdown-it plugin for embedding yumeDSL tags inside Markdown documents |
| `yume-dsl-shiki-highlight` | Shiki-based syntax highlighting plugin for raw code blocks |

---

## Prerequisites

- **Node.js** >= 18
- **pnpm** (latest stable recommended)
- **Git**

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/anthropics/yumeDSL.git
cd yumeDSL

# Install dependencies
pnpm install

# Build all packages
pnpm run build

# Run the full test suite
pnpm run test
```

---

## Development Workflow

1. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feat/my-feature
   ```
2. **Make your changes** in the relevant package(s).
3. **Run lint** and fix any errors:
   ```bash
   pnpm run lint
   ```
4. **Run verification** to confirm nothing is broken:
   ```bash
   pnpm run verify        # lint + unit tests (normal changes)
   pnpm run verify:build  # lint + tests + full build (build-impacting changes)
   ```
5. **Commit** using the conventions below.
6. **Open a pull request** against `main`.

---

## Commit Conventions

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Usage |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation-only changes |
| `test` | Adding or updating tests |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `chore` | Build, CI, or tooling changes |

**Examples:**

```
feat: add walkTokens helper
fix: inline-close bug for dual-form tags
docs: update pipe parameter examples
refactor: consolidate buffer state into BufferState object
```

---

## Code Guidelines

- **No `as any`** -- type assertions that bypass the type checker are not accepted in any committed code.
- **Avoid `any`** -- prefer `unknown`, generics, or union types. Use `any` only at clear library boundaries after exhausting narrower type alternatives.
- **Prefer type guards** -- use `typeof`, `in`, discriminated unions, or custom type-guard functions instead of type casts.
- **Zero runtime dependencies** -- the core `yume-dsl-rich-text` package must remain dependency-free. Development dependencies (testing, building) are fine.
- **Keep exports intentional** -- only export symbols that are part of the public API. Internal helpers should not leak into `index.ts`.

---

## Testing

- All new parser or API behavior must have at least one corresponding test.
- Golden/snapshot tests live alongside each package's test directory.
- Run fast unit tests:
  ```bash
  pnpm run test:dsl
  ```
- Run the full test suite:
  ```bash
  pnpm run test
  ```
- Do **not** modify existing test expectations without clearly explaining why the old expectation was incorrect.
- When adding a new tag form, handler helper, or utility, include both positive and negative test cases.

---

## Reporting Bugs

Please use the [bug report template](https://github.com/anthropics/yumeDSL/issues/new?template=bug_report.md) on GitHub. Include:

- A **minimal reproduction** (smallest possible input that triggers the bug)
- **Expected** vs. **actual** behavior
- **Node.js version** and **operating system**
- The **package version** (`yume-dsl-rich-text` version from `package.json`)

---

## Suggesting Features

Open a [feature request issue](https://github.com/anthropics/yumeDSL/issues/new?template=feature_request.md). Please:

- Describe the **use case** before proposing a solution
- Explain why existing APIs or workarounds are insufficient
- If possible, sketch the desired API surface (function signatures, option names)

---

## License

By contributing you agree that your contributions will be licensed under the [MIT License](https://opensource.org/licenses/MIT).

All packages in the yumeDSL monorepo are released under the MIT License.
