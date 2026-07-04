# Chapter 2: Make & Automation

> "If you have to do it twice, automate it."

In ML projects, you constantly run the same sequences of commands: install dependencies, lint code, run tests, serve models, start pipelines. Makefiles turn these multi-step workflows into single, memorable commands that everyone on the team can use without reading a manual.

---

## What you will learn

- Why automation is essential for reproducible ML workflows
- How Makefiles work (targets, recipes, phony targets)
- How to use the project's Make commands effectively
- How our Makefile is structured under the hood

---

## The Problem

Without automation, onboarding looks like this:

```bash
# "Just run these commands in this order..."
poetry install --with dev
poetry run black --check .
poetry run isort --check-only .
poetry run ruff check .
poetry run pyright mlops/
poetry run pytest tests/ --cov=mlops ...
```

Six commands. Easy to forget one. Easy to get the order wrong. Easy to pass the wrong flags. And when the flags change, everyone has to update their muscle memory.

With Make, onboarding looks like this:

```bash
make install-dev
make lint
make test
```

Three commands. Self-documenting. Always correct.

---

## How Make Works (the 30-second version)

A Makefile is a collection of **targets**. Each target has a **recipe** (the commands to run):

```makefile
target-name: ## Description of what this does
    @command-to-execute
```

- The `@` prefix suppresses echoing the command itself (cleaner output)
- The `##` comment becomes the help text when you run `make help`
- `.PHONY` declares targets that don't produce files (all of ours are phony)

---

## Available Commands

Run `make` (or `make help`) to see all commands with descriptions:

### 🔧 Setup

| Command | What it does |
|---------|--------------|
| `make install` | Install main dependencies only |
| `make install-dev` | Install main + dev dependencies |

### 🧹 Code Quality

| Command | What it does |
|---------|--------------|
| `make lint` | Run all linting tools (read-only check) |
| `make lint-fix` | Auto-fix linting issues (modifies files) |
| `make black` | Run black formatter |
| `make isort` | Sort imports |
| `make ruff` | Run ruff linter |
| `make pyright` | Run static type checker |

### 🧪 Testing

| Command | What it does |
|---------|--------------|
| `make test` | Run the full test suite with coverage |

### 🚀 Model Serving

| Command | What it does |
|---------|--------------|
| `make model-serve` | Serve the model locally (no Docker) |
| `make model-start` | Start the model container (Docker) |
| `make model-stop` | Stop the model container |

### 🔄 Orchestration

| Command | What it does |
|---------|--------------|
| `make airflow-start` | Start Airflow + MLflow services |
| `make airflow-stop` | Stop Airflow services |

---

## The Typical Development Loop

Here is the workflow you will follow on a daily basis:

```bash
# 1. Start your day — pull latest changes and install
git pull
make install-dev

# 2. Write code...

# 3. Check quality before committing
make lint-fix   # auto-fix what it can
make lint       # verify everything passes
make test       # ensure nothing is broken

# 4. Commit and push
git add . && git commit -m "feat: add new transformer"
git push
```

---

## Under the Hood

Our Makefile delegates to scripts in the `scripts/` directory. This keeps the Makefile clean and allows the scripts to handle complex logic (argument parsing, environment detection, etc.):

```makefile
lint: ## Runs linting tools
    @./scripts/lint

model-serve: ## Serves the model in local environment
    @./scripts/serve-model "./artifacts/models/churn/model.flm" \
        --app-title "Churn classifier" \
        --app-description "Predict whether a customer will leave" \
        --app-version "1.0.0"
```

### The self-documenting help system

The `help` target uses `grep` and `awk` to extract all `##` comments and display them as a formatted table:

```makefile
help:
    @grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | \
        awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-30s\033[0m %s\n", $$1, $$2}'
```

This means every new target you add with a `##` comment automatically appears in the help output. No manual documentation needed.

---

## Best Practices

1. **Always run `make lint` before committing.** CI will catch it anyway, but it is faster to catch locally.
2. **Use `make lint-fix` liberally.** Let the tools do the formatting work for you.
3. **Run `make test` before pushing.** Broken tests block the entire team.
4. **Add `##` comments to new targets.** Future you will thank present you.

---

## Key takeaways

| Concept | Benefit |
|---------|---------|
| Single-command workflows | No tribal knowledge needed |
| Self-documenting targets | `make help` is always up to date |
| Script delegation | Complex logic stays out of the Makefile |
| Consistent interface | Same commands work for everyone |

---

**Next chapter:** [Package Structure](../package/README.md) — learn how we organise ML code as a proper Python package.

