# Uncoiled

A dependency injection framework for modern Python.

## Documentation

- [[Implementation Plan]] - Full design and phased implementation plan
- [[Competitive Comparison]] - How uncoiled compares to Dependency Injector, Dishka, and svcs
- [[FastAPI Integration Review]] - API review of the example app and FastAPI integration
- [[API Reference]] - Key types and their usage

## Development Workflow

- **Issues** track all tasks
- **Wiki** stores design docs and plans
- A task is **done** when CI is passing on the branch and the PR is merged to main

### Working on a task

1. Pick an issue and assign yourself
2. Create a branch prefixed with the issue number (e.g. `97-rename-pytest-inject`)
3. Implement with tests; ensure `uv run ty check && uv run ruff check && uv run ruff format --check && uv run pytest` passes locally
4. Open a PR referencing the issue (e.g. `Closes #97`)
5. CI runs automatically on the PR ([Python CI workflow](https://github.com/textbook/uncoiled/actions))
6. Once CI is green and the PR is reviewed, merge to main
