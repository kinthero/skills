---
name: python-uv
description: Use this skill when working on Python projects managed with uv. Follow uv-based dependency, execution, testing, and formatting workflows.
---

# Python with uv

When working on a Python project:

1. Inspect `pyproject.toml` before modifying dependencies.
2. Use `uv` for dependency management.
3. Prefer `uv run` for executing Python commands.
4. Prefer `uv add` and `uv remove` for dependency changes.
5. Do not use `pip install` unless the project explicitly requires it.
6. Do not create a separate virtual environment manually unless necessary.
7. Use the project's existing Python version and configuration.
8. Run the relevant tests after making changes.
9. Run formatting and linting when the project provides them.
10. Do not modify unrelated dependencies.
