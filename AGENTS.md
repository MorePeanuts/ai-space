# Repository Guidelines

## Project Structure

This uv workspace uses Jupyter notebooks to explore AI concepts. Organize experiments under `notebooks/` by topic, including `deep-learning/`, `llm/`, `reinforcement-learning/`, and `agents/`. Keep explanations and first implementations together so readers can follow the reasoning.

Place reusable code in `packages/<name>/src/<module>/` with tests in `packages/<name>/tests/`. Declare dependencies in the member’s `pyproject.toml`. Avoid modifying `sys.path` in notebooks.

Store datasets in the root `data/` directory and generated models, logs, and figures in `artifacts/`. Git ignores their contents except for `README.md` and `.gitkeep`. Document how to obtain any data needed to reproduce an experiment.

## Local Development

Run commands from the repository root. The project requires Python 3.14 or newer, and `.python-version` selects 3.14 for local development.

- `uv sync --locked` installs the locked dependencies in `.venv/`.
- `uv run jupyter lab` starts JupyterLab in the workspace environment.
- `uv add <dependency>` adds a shared notebook dependency. Commit the resulting changes to `pyproject.toml` and `uv.lock` together.
- `uv lock --check` checks that the lockfile matches the project metadata.

Use `uv run python` for Python commands unless a project specifies another interpreter.

## Coding Style and Naming

Follow PEP 8 with four-space indentation, `snake_case` for functions and variables, and `PascalCase` for classes. Use lowercase, hyphenated lesson names with two-digit prefixes where order matters, such as `01-linear-regression/01-from-scratch.ipynb`.

## Verification

Restart the kernel and run all cells in each changed notebook. Check plots and metrics, remove noisy logs, and clear sensitive outputs. Record random seeds when results depend on sampling.

Prefer pytest for package tests. Name test files `test_*.py` and run the affected package’s tests with `uv run --with pytest pytest packages/<name>/tests`.

## Commits and Pull Requests

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Use `<type>(<optional scope>): <description>`, for example `feat(notebooks): add linear regression from scratch` or `fix(data): handle missing labels`. Mark breaking changes with `!` before the colon or a `BREAKING CHANGE:` footer.

In pull requests, describe the learning goal, list verification steps, and link related issues when applicable. Include a plot or screenshot when it helps reviewers assess a visual change.
