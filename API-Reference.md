# API Reference

Quick reference for uncoiled's key types and patterns.

---

## Container

```python
from uncoiled import Container

c = Container()
c.register(MyService)                              # register a class
c.register(Impl, provides=Protocol)                # register against an interface
c.register(Impl, provides=Protocol, replace=True)  # explicitly replace existing
c.register_instance(config_obj)                    # register a pre-built instance
c.register_factory(factory_fn, return_type=T)      # register a factory callable
c.scan("myapp")                                    # discover @component classes

c.start()                                          # validate + instantiate singletons
c.get(MyService)                                   # resolve a type
c.get_all(Repository)                              # resolve all implementations
c.close()                                          # destroy in reverse order
```

### Duplicate registration guard

All `register*` methods raise `ValueError` if a registration already exists for the same type/qualifier key. Pass `replace=True` to override explicitly. `override()` uses `replace=True` internally.

---

## Component Decorator

```python
from uncoiled import Scope, component

@component                                          # defaults: singleton, no qualifier
@component(scope=Scope.REQUEST)                     # request-scoped
@component(provides=UserRepository)                 # register against a protocol
@component(scope=Scope.SINGLETON, qualifier="pg")   # qualified singleton
```

---

## Dependency Annotations

| Annotation | Behaviour |
|---|---|
| `T` | Resolve single instance |
| `T \| None` / `Optional[T]` | Resolve or `None` if unregistered |
| `list[T]` | Resolve all implementations |
| `Annotated[T, Qualifier("x")]` | Resolve with qualifier |
| `Annotated[str, EnvVar("DB_URL")]` | Inject from `os.environ` |
| Parameter with default | Skip if unregistered / env var unset |

---

## EnvVar Marker

Inject individual environment variables without a config dataclass:

```python
from uncoiled import EnvVar

class MyService:
    def __init__(
        self,
        db_url: Annotated[str, EnvVar("DATABASE_URL")] = ":memory:",
        port: Annotated[int, EnvVar("PORT")] = 8080,
        debug: Annotated[bool, EnvVar("DEBUG")] = False,
    ) -> None: ...
```

- Supports `str`, `int`, `float`, `bool` coercion
- Bool accepts: `1/true/yes/on` (truthy), `0/false/no/off` (falsy)
- Falls back to parameter default when env var is unset
- Raises `LookupError` when required (no default) and missing
- Skipped during graph validation (resolved from `os.environ`, not the container)

---

## FastAPI Integration

```python
from uncoiled.fastapi import (
    Inject,                    # route parameter shorthand
    RequestScopeMiddleware,    # ASGI middleware for request scope
    RequestValueProvider,      # declare request-extracted values
    configure_container,       # test helper (attach container without lifespan)
    inject_dependency,         # explicit Depends() factory
    uncoiled_lifespan,         # lifespan factory for FastAPI
)
```

### Route injection

```python
@app.get("/users")
def list_users(ctrl: Inject[UserController]) -> list[User]:
    return ctrl.list_users()
```

### Request value injection

Extract values from HTTP requests and inject them into request-scoped components:

```python
REQUEST_VALUES = [
    RequestValueProvider(
        TenantId,
        lambda r: TenantId(r.headers.get("x-tenant-id", "default")),
    ),
]

app.add_middleware(
    RequestScopeMiddleware,
    container=container,
    request_values=REQUEST_VALUES,
)
```

The controller receives `TenantId` via plain constructor injection — no HTTP imports needed in business logic.

### Lifespan safety

`uncoiled_lifespan()` checks for an existing container on `app.state` before setting one. If `configure_container()` was called first (e.g. in tests), the lifespan yields without overwriting it.

---

## Pytest Integration

```python
from uncoiled import Resolve

# inject fixture — resolve types from the container
def test_service(inject: Resolve) -> None:
    service = inject[UserService]
    assert service.do_thing() == expected

# override marker — swap implementations per test
@pytest.mark.uncoiled_override(UserRepository, MockRepo)
def test_with_mock(inject: Resolve) -> None:
    service = inject[UserService]
    assert isinstance(service.repo, MockRepo)
```

The pytest accessor is named `Resolve` (not `Inject`) to avoid collision with `uncoiled.fastapi.Inject`.
