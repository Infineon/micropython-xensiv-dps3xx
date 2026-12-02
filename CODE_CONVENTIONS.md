# Code conventions

These are the project's baseline conventions; no formatter or linter is currently enforced.

- Use four spaces for indentation in new Python code. Avoid unrelated formatting changes to existing code.
- Use `snake_case` for new functions and variables, `CapWords` for new classes, and `UPPER_SNAKE_CASE` for constants. Existing public driver methods use camelCase; preserve their names for compatibility unless an explicitly reviewed API migration is planned.
- Keep code compatible with MicroPython and avoid unnecessary dependencies or memory-heavy approaches.
- Add or update docstrings for public functionality; use comments to explain non-obvious behavior, register access, or hardware workarounds.
- Include a practical test or example when adding or changing behavior. Where hardware is required, document the board, DPS3xx variant, and I2C setup used.