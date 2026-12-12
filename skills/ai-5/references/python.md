# Python standards

*Based on [PEP 8](https://peps.python.org/pep-0008/), [PEP 257](https://peps.python.org/pep-0257/), [PEP 484](https://peps.python.org/pep-0484/), and the [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html).*

## Formatting

- **Indentation**: 4 spaces, never tabs.
- **Line length**: 88 (black/ruff default) to 100; soft limit.
- **Quotes**: double quotes with `ruff format`; be consistent.
- **Encoding**: UTF-8; files end with a newline.
- **Imports**: one per line, grouped stdlib → third-party → local, alphabetical within groups. Never use wildcard imports (`from x import *`).

## Naming

- `snake_case` for functions, methods, variables, module names.
- `PascalCase` for classes and exceptions (exception names end in `Error`).
- `UPPER_SNAKE_CASE` for module-level constants.
- Prefix non-public internals with a single underscore `_private`.
- Avoid shadowing builtins (`list`, `dict`, `id`, `type`).

## Typing

- Type hints on every public function: parameters and return types.
- Use `from __future__ import annotations` or modern syntax (`list[int]`, `X | None`).
- `mypy` (or `pyright`) must pass; be strict on new code (`disallow_untyped_defs`).
- `TypedDict`/`dataclass` over raw dicts at API boundaries.

## Structure & Design

- **Project layout**: `src/` layout with `pyproject.toml`.

```
project/
├── src/
│   └── mypackage/
│       ├── __init__.py
│       ├── core.py
│       └── cli.py
├── tests/
│   ├── conftest.py
│   └── test_core.py
├── pyproject.toml
└── README.md
```

- **Dependency management**: `uv` (preferred, fast) or Poetry; declare everything in `pyproject.toml`; never commit `requirements.txt` pin dumps for libraries.
- Prefer `dataclass` (or `attrs`) for data carriers; `enum` for fixed sets; `Protocol` for structural interfaces.
- Keep functions small and pure where possible; classes only when state or the domain calls for them.

## Error Handling

- Raise specific exceptions with informative messages; never `raise Exception`.
- Never use bare `except:`; catch the narrowest exception needed; `except SomeError as e:`.
- Use `contextlib.suppress` only for deliberate, documented ignoring.
- Prefer `with` blocks for resource management (files, locks, connections).
- `raise ... from e` to preserve exception chains.

## Performance

- Prefer comprehensions over manual loops for transformations.
- Generators for large/iterable pipelines; avoid materializing huge lists.
- Use `join` over string concatenation in loops.
- Profile before optimizing (`cProfile`, `py-spy`).

## Tooling

- **Formatter/Linter**: [Ruff](https://github.com/astral-sh/ruff) (`ruff check` + `ruff format`) — replaces flake8, isort, black.
- **Static analysis**: mypy or pyright.
- **Testing**: [pytest](https://github.com/pytest-dev/pytest) with fixtures, `parametrize`, and `pytest-cov`.
- **Security**: `bandit` or ruff's `S` rules; `pip-audit` for dependency CVEs.

## Recommended `pyproject.toml` (excerpt)

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "SIM", "S", "ASYNC"]

[tool.mypy]
strict = true

[tool.pytest.ini_options]
addopts = "-ra --strict-markers"
testpaths = ["tests"]
```