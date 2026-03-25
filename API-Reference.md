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
| `logging.Logger` | Auto-inject module-named logger |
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

## Logger Injection

`logging.Logger` dependencies are auto-provided without registration:

```python
import logging

class UserService:
    def __init__(self, repo: UserRepository, logger: logging.Logger) -> None:
        self.repo = repo
        self.logger = logger  # auto-named after the module, e.g. "myapp.services"
```

- Logger name is derived from `component.__module__`
- No `container.register()` call needed
- Explicit registration overrides auto-injection:

```python
custom = logging.getLogger("custom")
container.register_instance(custom, type_=logging.Logger)
# all components now receive the "custom" logger
```

- Skipped during graph validation (auto-provided, like EnvVar)

### `from __future__ import annotations` caveat

When using deferred annotations (PEP 563), the `import logging` must remain at the top level (not inside `TYPE_CHECKING`). The container uses `inspect.get_annotations(eval_str=True)` which needs to resolve `logging.Logger` at runtime. Suppress the lint warning with `# noqa: TC003`.

---

## Generator Factories

Factory callables can `yield` instead of `return`. The container advances the generator to get the instance, and runs cleanup code after `yield` on `close()`/`aclose()`:

```python
def db_connection() -> Connection:
    conn = connect("postgres://...")
    yield conn
    conn.close()  # runs on container.close()

container.register_factory(db_connection, return_type=Connection)
```

Async generators are supported via `astart()`/`aclose()`:

```python
async def async_pool() -> Pool:
    pool = await create_pool("postgres://...")
    yield pool
    await pool.close()
```

Using an async generator factory with sync `start()` raises `TypeError`.

---

## Dependency Graph Visualisation

```python
print(container.visualise())
```

Returns a Mermaid flowchart string. Embed in Markdown:

````
```mermaid
container.visualise()
```
````

Nodes are colour-coded by scope (green=singleton, orange=transient, blue=request). EnvVar and Logger deps appear as parallelogram-shaped nodes with dashed edges. Optional dependencies use dashed edges.

---

## Configuration: EnvVar vs config_properties

Two mechanisms exist for injecting values from environment variables. Use whichever fits:

### `EnvVar` — for standalone values

Best for 1-2 values where a config dataclass would be overhead:

```python
class SqliteRepo:
    def __init__(self, db_url: Annotated[str, EnvVar("DATABASE_URL")] = ":memory:") -> None:
        self._conn = sqlite3.connect(db_url)
```

- Resolved at **container resolution time** (when `get()` is called)
- Reads directly from `os.environ`
- Supports inline defaults via parameter defaults

### `@config_properties` + `EnvSource` — for structured config groups

Best for related settings that belong together:

```python
@config_properties("db")
@dataclass(frozen=True)
class DbConfig:
    host: str = "localhost"
    port: int = 5432
    name: str = "mydb"
    user: str = "app"
    password: str = ""

container.register_instance(bind_config(DbConfig, EnvSource()))
# reads DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD
```

- Resolved at **registration time** (when `bind_config()` is called)
- Supports layered sources: env vars, `.env` files, YAML, programmatic overrides
- Relaxed binding: `DB_HOST`, `db-host`, `db.host` all normalise to the same key
- Profile support via `UNCOILED_PROFILES`

### When to use which

| Scenario | Use |
|----------|-----|
| Single connection string or API key | `EnvVar` |
| Group of related settings (DB, cache, auth) | `config_properties` |
| Need `.env` files or YAML | `config_properties` |
| Need profile-specific config | `config_properties` |
| Simple app, minimal config | `EnvVar` |

They can coexist — use `EnvVar` for ad-hoc values and `config_properties` for structured groups.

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

---

## Thread Safety and Concurrency

### Design model

Uncoiled is designed for **single-threaded async** applications (the typical FastAPI/Starlette model). The container itself has no internal locking.

### What's safe

- **Async request handling** — `RequestScope` uses `contextvars.ContextVar`, so concurrent async requests are fully isolated without locks
- **Read-only access after `start()`** — once the container is started, calling `get()` from multiple async tasks is safe because singleton resolution is cached and the GIL protects dict reads
- **`override()` in tests** — safe in single-threaded pytest; overrides are scoped to a context manager

### What's not safe

- **Concurrent registration from multiple threads** — do not call `register()`, `scan()`, or `register_instance()` from multiple threads simultaneously. All registration should happen before `start()`
- **Calling `start()` or `close()` from multiple threads** — lifecycle operations are not atomic

### Recursive resolution

If a factory or init_method calls `container.get()` for the same type being resolved, Python's default recursion limit will raise `RecursionError`. This is an application bug (circular factory dependency) — the container does not use locks that could deadlock in this scenario (unlike [dishka #317](https://github.com/reagento/dishka/issues/317)).

### Recommendations

- Register everything before calling `start()`
- Use `async with container` or the `uncoiled_lifespan` for lifecycle management
- For multi-threaded applications, use `fork()` to create per-thread child containers with shared registrations but independent instance caches
