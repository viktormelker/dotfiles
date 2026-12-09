---
name: python-coding-standards
description: Use when writing, refactoring, or reviewing production Python, especially function signatures, return types, API endpoints, command handlers, or external payloads. For pytest-only work, use python-testing instead.
---

# Python coding standards

Check the repository's supported Python version, instructions, and nearby code first. Follow local patterns unless they conflict with an explicit standard below. If repository instructions conflict with this skill, flag the conflict rather than silently changing the convention.

## Requirements

- Type all function and method parameters, apart from conventional `self` and `cls`. Do not introduce deprecated functions.
- Keep imports at module scope unless a real constraint requires otherwise. Resolve circular imports by changing the module structure rather than hiding them in functions.
- Do not use `assert` in production code. Python can omit it under optimization. If a precondition fails, raise an explicit exception rather than only logging a warning.
- Use descriptive names and keep the term for the same concept consistent across the codebase.

## Design defaults

- Keep HTTP endpoints, handlers, and functions narrow. Add only inputs you need and use types that express their constraints. Use `Enum` or `StrEnum` for a closed set of values, a set when duplicates aren't allowed and order doesn't matter, and a typed model such as a Pydantic model rather than a loose `dict` when it fits the repo's stack.
- Validate and convert external inputs into domain types at entry. Convert domain values back at the response boundary. Don't repeat type checks inside code that controls and already knows the type. Make APIs and handlers idempotent where their semantics allow it.
- Prefer a dataclass or named tuple to a bare tuple when returning several meaningful values. If an optional return conflates two operations, consider splitting them. Keep `T | None` when absence is part of the contract.
- Prefer pure functions and keep side effects at the edges. Extract a function when a distinct concern emerges, not to meet a line count.
- Prefer keyword arguments when they clarify a call, comprehensions over map/reduce when clearer, and positive `if` conditions except for early guard clauses.

For a concrete example of keeping wire data out of domain logic, see [Typed boundaries](references/typed-boundaries.md).
