# FastAPI Integration Review

API review of the example FastAPI app ([PR #93](https://github.com/textbook/uncoiled/pull/93)), evaluating the developer experience of uncoiled's FastAPI integration.

---

## What works well

### Route injection

`Inject[T]` in route signatures is concise and self-documenting:

```python
@app.get("/users")
def list_users(ctrl: Inject[UserController]) -> list[User]:
    return ctrl.list_users()
```

### Component registration

Both the simple and explicit forms are clear:

```python
@component                                              # auto-wired
@component(provides=UserRepository, scope=Scope.SINGLETON)  # explicit protocol binding
```

### Configuration binding

Spring-like `@config_properties` + `bind_config` with sensible defaults:

```python
@config_properties("db")
@dataclass(frozen=True)
class DbConfig:
    url: str = ":memory:"

container.register_instance(bind_config(DbConfig, EnvSource()))
```

### Testing story

Unit tests need zero framework — constructing `UserController(repo=mock)` directly proves DI hasn't infected business logic. The pytest plugin (`inject` fixture, `uncoiled_container` override, `@pytest.mark.uncoiled_override` marker) provides a clean layered testing experience.

---

## Resolved issues

All issues from the original API review have been addressed:

| Issue | Resolution |
|-------|------------|
| [#97](https://github.com/textbook/uncoiled/issues/97) | Pytest accessor renamed from `Inject` to `Resolve` — `Inject` is now exclusively the FastAPI route marker ([PR #103](https://github.com/textbook/uncoiled/pull/103)) |
| [#98](https://github.com/textbook/uncoiled/issues/98) | Module-level container setup replaced with `create_default_app()` factory — importing the module no longer triggers side effects ([PR #105](https://github.com/textbook/uncoiled/pull/105)) |
| [#99](https://github.com/textbook/uncoiled/issues/99) | `uncoiled_lifespan()` now detects a pre-configured container and skips overwriting it ([PR #104](https://github.com/textbook/uncoiled/pull/104)) |
| [#100](https://github.com/textbook/uncoiled/issues/100) | `register()`, `register_instance()`, and `register_factory()` now raise `ValueError` on duplicates — pass `replace=True` to override explicitly ([PR #106](https://github.com/textbook/uncoiled/pull/106)) |

---

## Design decisions

### Pydantic integration — not needed

Evaluated whether to add pydantic for request validation or configuration. Conclusion: not worth building in.

- **Request/response models**: a choice the app makes, not the framework. FastAPI handles both dataclasses and Pydantic models already.
- **Configuration**: users who want pydantic config can combine `pydantic-settings` with `register_instance()` — a one-liner that works today with no framework changes. Adding a pydantic dependency (or optional dep) is not justified when the existing config system (`EnvSource`, `DotEnvSource`, `YamlSource`) already handles type coercion for common types.

### Implementation status vs plan

The actual implementation diverges from the [[Implementation Plan]] in a few structural ways:

| Plan | Actual |
|------|--------|
| `uncoiled.pytest` subpackage | Single `_pytest.py` module (simpler, sufficient) |
| `uncoiled.fastapi` subpackage | Single `fastapi.py` module |
| `Annotated[T, Inject]` syntax for routes | `Inject[T]` via `__class_getitem__` (more concise) |
| Pytest accessor called `Inject` | Renamed to `Resolve` to avoid collision with FastAPI's `Inject[T]` |

These are reasonable simplifications — the flat module approach avoids unnecessary package nesting while the `Inject[T]` syntax is more ergonomic than `Annotated[T, Inject]`.

### Request-scoped value injection

Added in [PR #102](https://github.com/textbook/uncoiled/pull/102). `RequestValueProvider` declares values extracted from HTTP requests (e.g. tenant ID from a header) and seeds them into the container's request scope. The controller receives these via plain constructor injection — no HTTP imports needed in business logic.

```python
REQUEST_VALUES = [
    RequestValueProvider(
        TenantId,
        lambda r: TenantId(r.headers.get("x-tenant-id", "default")),
    ),
]
app.add_middleware(RequestScopeMiddleware, container=c, request_values=REQUEST_VALUES)
```

### EnvVar marker

Added in [PR #107](https://github.com/textbook/uncoiled/pull/107). Lightweight alternative to `@config_properties` for injecting a single env var:

```python
class SqliteUserRepository:
    def __init__(self, db_url: Annotated[str, EnvVar("DATABASE_URL")] = ":memory:") -> None: ...
```

Supports `str`, `int`, `float`, `bool` coercion. Falls back to parameter default when unset; raises `LookupError` when required and missing.

### Duplicate registration guard

`register()` now raises `ValueError` if a registration already exists for the same type/qualifier key. Pass `replace=True` to override explicitly. `override()` (the scoped test mechanism) uses `replace=True` internally. `scan()` tracks seen classes to avoid duplicates when the same `@component` appears in multiple modules of a package.
