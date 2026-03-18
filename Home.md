# Uncoiled

A dependency injection framework for modern Python.

## Documentation

- [[Implementation Plan]] - Full design and phased implementation plan
- [[Competitive Comparison]] - How uncoiled compares to Dependency Injector, Dishka, and svcs
- [[FastAPI Integration Review]] - API review of the example app and FastAPI integration (#93)

## Development Workflow

- **Issues** track all tasks, labelled by phase (`phase:1-foundation` through `phase:5-polish`)
- **Wiki** stores design docs and plans
- A task is **done** when CI is passing on the branch and the PR is merged to main

### Working on a task

1. Pick an issue and assign yourself
2. Create a branch (e.g. `1-errors`)
3. Implement with tests; ensure `uv run ty check && uv run ruff check && uv run ruff format --check && uv run pytest` passes locally
4. Open a PR referencing the issue (e.g. `Closes #1`)
5. CI runs automatically on the PR ([Python CI workflow](../../actions))
6. Once CI is green and the PR is reviewed, merge to main
