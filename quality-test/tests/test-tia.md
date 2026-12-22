# Test Impact Analysis (TIA) / Selective Test Execution

## Overview
**Test Impact Analysis (TIA)** — also known as **Selective Test Execution** — restricts test runs to **only the changed code and the tests that directly or transitively depend on it**, instead of executing the entire codebase's test suite on every edit or commit.

By mapping the dependency graph or coverage traces between source files and test files, TIA delivers fast feedback loops in large repositories and monorepos while reserving full-suite execution for release gates or nightly builds.

---

## Core Principle: Test What Changed, Not Everything

1. **Identify Changed Files**: Inspect `git diff` (working tree, staged changes, or PR base branch) to list modified modules.
2. **Resolve Impacted Scope**:
   - **File/Import Graph (Static TIA)**: Walk reverse dependencies (who imports the changed module) to find affected tests.
   - **Coverage-Based (Dynamic TIA)**: Use previous test-to-line coverage mappings to select only tests that executed the modified lines.
   - **Workspace/Package Graph (Monorepos)**: Run tests only for packages/workspaces affected by the diff.
3. **Execute Selectively**: Run only the impacted subset locally and on PR checks.

---

## Practical Implementations

### 1. Python (`pytest` + `pytest-testmon` or `git diff`)

```bash
# Coverage-based dynamic TIA with pytest-testmon (tracks line-level dependencies)
pytest --testmon

# Selective execution based on changed test/source paths via git diff
git diff --name-only origin/main...HEAD -- '*.py'
# Pass affected test files directly instead of running the full suite:
pytest tests/unit/test_billing.py tests/unit/test_orders.py
```

### 2. TypeScript / JavaScript (`Vitest`, `Jest`, `Turborepo`, `Nx`)

```bash
# Vitest: run tests related to uncommitted changes
npx vitest run --changed

# Vitest: run tests affected since a specific branch or commit
npx vitest run --changed=origin/main

# Jest: run tests related to files changed since main
npx jest --changedSince=main

# Monorepo (Turborepo / Nx): test only affected workspaces
npx turbo run test --filter=...[origin/main]
npx nx affected -t test --base=origin/main
```

### 3. CI / CD Selective Gate (GitHub Actions)

```yaml
# .github/workflows/pr-tia.yml
- name: Run impacted tests only
  run: |
    npx vitest run --changed=origin/${{ github.base_ref }}
```

---

## When to Fall Back to the Full Test Suite

Selective execution is the default for iterative development and PR feedback, **except** when changes affect global state or shared foundations:
- **Core configuration & dependencies**: `package.json`, `pyproject.toml`, `tsconfig.json`, lockfiles, or CI workflows.
- **Shared test harnesses / fixtures**: `conftest.py`, `setupTests.ts`, database migrations, or global mocks.
- **Nightly / Release Gates**: Scheduled full-suite runs to catch subtle integration issues outside static/dynamic dependency graphs.
