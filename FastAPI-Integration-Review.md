# FastAPI Integration Review

API review of the example FastAPI app ([PR #93](../../pull/93)), evaluating the developer experience of uncoiled's FastAPI integration.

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

## Open issues

| Issue | Summary |
|-------|---------|
| [#97](../../issues/97) | `Inject` naming collision — pytest and FastAPI modules both export an `Inject` class with different semantics |
| [#98](../../issues/98) | Module-level container setup causes import side effects in tests |
| [#99](../../issues/99) | `configure_container` can be silently overwritten by lifespan |
| [#100](../../issues/100) | Implicit "last registration wins" override pattern is unclear |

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

These are reasonable simplifications — the flat module approach avoids unnecessary package nesting while the `Inject[T]` syntax is more ergonomic than `Annotated[T, Inject]`.
