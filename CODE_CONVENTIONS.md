# Code conventions

CI checks linting and formatting with [Ruff](https://docs.astral.sh/ruff/) (see [ruff.toml](ruff.toml)) and spelling with `codespell`. Run `ruff check` and `ruff format` locally before opening a pull request.

- Use four spaces for indentation in new Python code. Avoid unrelated formatting changes to existing code.
- Use `snake_case` for new functions and variables, `CapWords` for new classes, and `UPPER_SNAKE_CASE` for constants. Existing public driver methods use camelCase; preserve their names for compatibility.
- Keep code compatible with MicroPython and avoid unnecessary dependencies or memory-heavy approaches.
- Add or update docstrings for public functionality; use comments to explain non-obvious behavior, register access, or hardware workarounds.
- Include a practical test or example when adding or changing behavior. Where hardware is required, document the board, DPS3xx variant, and I2C setup used.
