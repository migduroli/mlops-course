# Chapter 1: The Development Environment

> "A craftsman is only as good as their workshop."

Before writing a single line of ML code, you need a development environment that is **reproducible**, **isolated**, and **shareable**. This chapter teaches you how to set one up properly.

---

## What you will learn

- Why Python version management matters for ML projects
- How to use `pyenv` to control your Python version per project
- How to use `poetry` to manage dependencies deterministically
- How to configure code quality tools that catch bugs before they reach production

---

## The Problem

Imagine this scenario: you train a model on your laptop with Python 3.11 and numpy 1.26. Your colleague tries to reproduce it with Python 3.9 and numpy 1.24. The results differ. The model behaves differently. Nobody knows why.

This is the "it works on my machine" problem, and in ML it is especially dangerous because numerical differences can silently corrupt your results without raising a single error.

The solution? **Pin everything.** The Python version. The dependencies. The tool configurations. All of it.

---

## Step 1: Python Version Management with pyenv

[pyenv](https://github.com/pyenv/pyenv) lets you install and switch between multiple Python versions without touching your system Python.

### Installation

```bash
# macOS
brew install pyenv

# Linux
curl https://pyenv.run | bash
```

After installation, add the following to your shell config (`.zshrc`, `.bashrc`, etc.):

```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```

### How we use it

This project requires **Python 3.12**. The `.python-version` file at the repository root tells pyenv which version to activate automatically:

```bash
# Install the required version
pyenv install 3.12.2

# The .python-version file handles the rest automatically
cat .python-version
# 3.12.2
```

### Essential commands

| Command | What it does |
|---------|--------------|
| `pyenv install 3.12.2` | Install a specific Python version |
| `pyenv versions` | List all installed versions |
| `pyenv local 3.12.2` | Set the version for the current directory |
| `pyenv global 3.12.2` | Set the default version system-wide |
| `pyenv shell 3.12.2` | Override the version for the current shell session |

### What about conda?

If you prefer [conda](https://docs.conda.io/en/latest/), you can use it as an alternative. Activate your environment with `conda activate <env-name>`, then install Poetry inside it with `pip install poetry`. The rest of the workflow remains the same.

---

## Step 2: Dependency Management with Poetry

[Poetry](https://python-poetry.org/) solves three problems at once:

1. **Dependency resolution**: it figures out compatible versions of all your packages
2. **Lock files**: it records the exact versions installed, so every team member gets the same environment
3. **Virtual environments**: it isolates your project from system packages

### Installation

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

### Our recommended configuration

We keep the virtual environment inside the project directory (`.venv/`). This makes it easy to locate and integrates well with IDEs:

```bash
poetry config virtualenvs.in-project true
```

### Essential commands

| Command | What it does |
|---------|--------------|
| `poetry install` | Install all dependencies from the lock file |
| `poetry add <pkg>` | Add a new dependency |
| `poetry add <pkg> --group dev` | Add a dev-only dependency |
| `poetry remove <pkg>` | Remove a dependency |
| `poetry update <pkg>` | Update a specific package |
| `poetry env info --path` | Show the virtual environment path |

### How pyenv and Poetry work together

When you run `poetry install`, Poetry will use whichever Python version pyenv has activated for the current directory. This is why the `.python-version` file matters: it ensures Poetry always builds your environment with the correct interpreter.

---

## Step 3: Code Quality Tools

A professional ML project is not just about models. It is about **maintainable code**. We enforce quality through automated tools, all configured in `pyproject.toml`:

| Tool | Purpose | Run with |
|------|---------|----------|
| [ruff](https://docs.astral.sh/ruff/) | Fast linter (catches bugs and style issues) | `make ruff` |
| [black](https://black.readthedocs.io/) | Opinionated code formatter | `make black` |
| [isort](https://pycqa.github.io/isort/) | Import sorter | `make isort` |
| [pyright](https://microsoft.github.io/pyright/) | Static type checker | `make pyright` |
| [pytest](https://docs.pytest.org/) | Testing framework | `make test` |

All tools share a consistent line length of **120 characters** and are configured to ignore notebooks and build directories.

### Running everything at once

```bash
# Check for issues
make lint

# Auto-fix what can be fixed
make lint-fix
```

---

## Putting it all together

Here is the complete setup flow for a new developer joining the project:

```bash
# 1. Install pyenv (if not already installed)
brew install pyenv  # or curl https://pyenv.run | bash

# 2. Install the required Python version
pyenv install 3.12.2

# 3. Clone the repository
git clone git@github.com:migduroli/mlops-course.git && cd mlops-course

# 4. Install all dependencies (pyenv activates 3.12.2 automatically)
make install-dev

# 5. Verify everything works
make lint && make test
```

That's it. You now have a fully reproducible, isolated development environment.

---

## Key takeaways

| Principle | Tool | Benefit |
|-----------|------|---------|
| Pin the Python version | pyenv + `.python-version` | Every developer uses the same interpreter |
| Lock dependencies | Poetry + `poetry.lock` | Bit-for-bit reproducible installs |
| Automate quality | ruff, black, isort, pyright | Catch bugs before they reach production |
| Use Make | Makefile | One command to rule them all |

---

**Next chapter:** [Make & Automation](../make/README.md) — learn how we use Makefiles to turn complex workflows into simple commands.

