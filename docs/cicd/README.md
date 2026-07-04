# Chapter 4: CI/CD for ML Projects

> "If it hurts, do it more frequently, and bring the pain forward." — Martin Fowler

Continuous Integration and Continuous Delivery (CI/CD) is what transforms a collection of scripts into a professional software project. Every push to the repository triggers automated checks that catch bugs, style violations, and regressions before they reach production.

---

## What you will learn

- What CI and CD mean in the context of ML projects
- How our GitHub Actions pipeline works
- What checks run automatically on every push
- How to read and fix CI failures

---

## The Concepts

### Continuous Integration (CI)

CI answers one question: **"Did this change break anything?"**

Every time code is pushed to any branch, an automated pipeline:
1. Checks out the code in a clean environment
2. Installs dependencies from scratch
3. Runs linters, formatters, and type checkers
4. Executes the full test suite
5. Reports pass/fail back to the pull request

If any step fails, the merge is blocked. This ensures `main` is always in a working state.

### Continuous Delivery (CD)

CD answers a different question: **"Can we deploy this right now?"**

It extends CI by ensuring that code which passes all checks is automatically packaged and ready for deployment. In an ML context, this might mean:
- Building a Docker image with the latest model
- Pushing to a container registry
- Triggering a model redeployment

---

## Our Pipeline

We use **GitHub Actions** to run our CI/CD pipeline. Here is what happens on every push:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Commit     │     │    Code      │     │    Test      │
│   Linting    │────▶│   Quality    │────▶│    Suite     │
│              │     │              │     │              │
│ commitlint   │     │ black        │     │ pytest       │
│              │     │ isort        │     │ coverage     │
│              │     │ ruff         │     │              │
│              │     │ pyright      │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
```

### Stage 1: Commit Linting

We enforce [Conventional Commits](https://www.conventionalcommits.org/) using [commitlint](https://commitlint.js.org/). This means every commit message must follow a structured format:

```
type(scope): description

# Examples:
feat(churn): add new outlier clipping transformer
fix(pipeline): correct feature selector threshold
docs(readme): update installation instructions
test(api): add integration tests for /churn endpoint
```

The configuration lives in [`commitlint.config.js`](../../commitlint.config.js) at the repository root.

**Why?** Because structured commits enable automatic changelog generation, semantic versioning, and make `git log` actually useful.

### Stage 2: Code Quality

Four tools run in sequence, each catching a different class of issue:

| Tool | What it catches | Auto-fixable? |
|------|----------------|---------------|
| [black](https://black.readthedocs.io/) | Inconsistent formatting | Yes (`make black`) |
| [isort](https://pycqa.github.io/isort/) | Disordered imports | Yes (`make isort`) |
| [ruff](https://docs.astral.sh/ruff/) | Bugs, unused imports, style issues | Partially (`make lint-fix`) |
| [pyright](https://microsoft.github.io/pyright/) | Type errors | No (must fix manually) |

### Stage 3: Testing

The full pytest suite runs with:
- **Parallel execution** (`-nauto`) for speed
- **Coverage reporting** (minimum threshold: 50%)
- **JUnit XML output** for GitHub Actions integration

---

## The Developer Workflow

Here is how CI/CD fits into your daily work:

```bash
# 1. Create a feature branch
git checkout -b feat/new-transformer

# 2. Write code...

# 3. Run the same checks locally (catches failures before pushing)
make lint && make test

# 4. Commit with a conventional message
git commit -m "feat(transformers): add variance threshold selector"

# 5. Push — CI runs automatically
git push origin feat/new-transformer

# 6. Open a PR — CI status appears on the PR page
#    ✅ All checks passed → ready to merge
#    ❌ Check failed → click "Details" to see what broke
```

---

## Reading CI Failures

When a check fails, GitHub shows a red ❌ next to the commit. Click **"Details"** to see the logs. Common failures and their fixes:

| Failure | Cause | Fix |
|---------|-------|-----|
| `black` check failed | Code not formatted | Run `make black` |
| `isort` check failed | Imports not sorted | Run `make isort` |
| `ruff` check failed | Linting error | Run `make lint-fix`, fix remaining manually |
| `pyright` check failed | Type error | Read the error, fix the types |
| `pytest` failed | Test regression | Read the traceback, fix the code |
| `commitlint` failed | Bad commit message | `git commit --amend` with proper format |

**Pro tip:** Always run `make lint && make test` locally before pushing. Catching failures locally is 10x faster than waiting for CI.

---

## What Makes ML CI/CD Different?

ML pipelines have unique challenges that traditional software does not:

| Challenge | Our solution |
|-----------|-------------|
| Training is expensive | We test preprocessing and inference, not full training |
| Data changes over time | We version datasets alongside code |
| Models are large binaries | We store artifacts externally, not in git |
| Metrics matter | We track model quality in MLflow, not just pass/fail |

---

## Key takeaways

1. **CI ensures `main` always works.** No broken code reaches the default branch.
2. **Run checks locally first.** `make lint && make test` is your safety net.
3. **Conventional commits are not bureaucracy.** They enable automation and make history readable.
4. **Fix CI failures immediately.** A broken pipeline blocks the entire team.

---

**Next chapter:** [MLflow](../mlflow/README.md) — learn how to track experiments and manage model versions.

