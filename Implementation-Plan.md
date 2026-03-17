# Uncoiled: Python DI Framework — Implementation Plan

## Context

The `uncoiled` package is a greenfield dependency injection framework for modern Python (>=3.12).
The competitive landscape has three main libraries — Dependency Injector (heavy boilerplate), Dishka (medium boilerplate, `FromDishka[T]` markers), and svcs (minimal but service-locator, not true DI).
All three require framework-specific markers at injection sites or manual `get()` calls.
Spring's constructor injection (resolve by inspecting `__init__` type annotations, no markers) is the model to follow.

The project skeleton already exists: `src/uncoiled/__init__.py`, pytest + ruff (ALL rules) + ty configured, Python 3.14, zero dependencies.

---

## Module Structure

```
src/uncoiled/
    __init__.py              # Public API re-exports
    _types.py                # Scope enum, Factory type alias, sentinels, protocols
    _errors.py               # Exception hierarchy + structured error messages
    _inspection.py           # __init__ signature introspection engine
    _graph.py                # Dependency graph builder, cycle detection, validation
    _component.py            # @component decorator + ComponentMetadata
    _qualifiers.py           # Qualifier annotation (via typing.Annotated)
    _scope.py                # SingletonScope, TransientScope, RequestScope
    _lifecycle.py            # Init/destroy hook management
    _container.py            # Container class (central runtime)
    _config/
        __init__.py          # Config public API
        _sources.py          # EnvSource, DotEnvSource, DictSource, YamlSource
        _binding.py          # @config_properties decorator
        _profiles.py         # Profile resolution (UNCOILED_PROFILES env var)
        _relaxed.py          # Relaxed binding name normalisation
    pytest/
        __init__.py          # Pytest plugin (auto-discovered via entry point)
        _fixtures.py         # Container + inject fixtures
        _overrides.py        # Override context manager helpers
    fastapi/
        __init__.py          # FastAPI integration
        _dependency.py       # Inject marker for Annotated[T, Inject]
        _middleware.py       # RequestScopeMiddleware (ASGI)
        _lifespan.py         # Container lifespan factory
    py.typed                 # PEP 561 marker
```

---

## Core API Design

### Component Registration (`_component.py`)

Decorator marks classes as DI-managed. Works with or without arguments:

```python
@component
class UserService: ...

@component(scope=Scope.TRANSIENT, qualifier="special")
class SpecialService: ...
```

Attaches `ComponentMetadata` (frozen dataclass) as `__uncoiled__` attribute. Does NOT modify class behaviour — purely a marker.

### Qualifier via `Annotated` (`_qualifiers.py`)

```python
def __init__(self, repo: Annotated[Repository, Qualifier("postgres")]): ...
```

Uses standard `typing.Annotated` — fully compatible with ty/mypy.

### Container (`_container.py`)

Central class with these groups of methods:

**Registration:** `register(cls, *, scope, qualifier, primary, init_method, destroy_method)`, `register_instance(instance, *, type_, qualifier)`, `register_factory(factory, *, return_type, scope, qualifier)`, `scan(*modules)` (finds `@component`-decorated classes).

**Validation & lifecycle:** `validate()` eagerly checks graph (called by `start()`). `start()` validates then instantiates all singletons — the fail-fast entry point. `close()` destroys in reverse creation order. Context manager and async variants for all lifecycle methods.

**Resolution:** `get(type_, qualifier=None) -> T`, `get_all(type_) -> list[T]`.

**Testing:** `override(type_, replacement, *, qualifier) -> ContextManager[None]`, `fork() -> Container` (child with shared registrations, independent instance cache).

### Dependency Resolution (`_inspection.py` + `_graph.py`)

`_inspection.py` extracts `DependencySpec` from each `__init__` parameter using `inspect.get_annotations` (PEP 649 deferred evaluation in 3.14) + `typing.get_origin`/`get_args`:

| Annotation                     | Behaviour                         |
|--------------------------------|-----------------------------------|
| `T`                            | Resolve single instance           |
| `T \| None` / `Optional[T]`    | Resolve or `None` if unregistered |
| `list[T]`                      | Resolve all implementations       |
| `Annotated[T, Qualifier("x")]` | Resolve with qualifier            |
| Parameter with default         | Skip if type unregistered         |

`_graph.py` builds a directed graph, validates with Kahn's algorithm (iterative topological sort), and collects **all** failures into a single `DependencyResolutionError`.

### Scopes (`_scope.py`)

- **Singleton** — one per container (default)
- **Transient** — new instance every resolution
- **Request** — one per request context, backed by `contextvars.ContextVar`

`ScopeManager` protocol allows custom scopes.

### Configuration (`_config/`)

Inspired by Spring Boot external config:

- **Layered sources** with clear precedence: programmatic overrides > env vars > profile-specific config file > default config file > .env file > dataclass field defaults
- **`@config_properties(prefix)`** decorator binds values to a frozen dataclass, with type coercion for `str`, `int`, `float`, `bool`, `Path`, `list[str]`
- **Relaxed binding**: `MY_DB_HOST`, `my-db-host`, `my.db.host` all normalise to `my.db.host`
- **Profiles**: `UNCOILED_PROFILES=prod,debug` activates profile-specific config files
- `.env` parser is hand-written (no dependency). YAML support gated behind optional `pyyaml` extra.

### Lifecycle (`_lifecycle.py`)

Two mechanisms (both auto-detected by the container):
1. `@component(init_method="connect", destroy_method="disconnect")` — explicit named methods
2. `Disposable` / `AsyncDisposable` protocol conformance — `close()` / `aclose()` called automatically

### Error Handling (`_errors.py`)

`DependencyResolutionError` aggregates all failures (not just the first). Each `ResolutionFailure` includes `kind`, `component`, `parameter`, human-readable `message`, and actionable `suggestion`:

```
DependencyResolutionError: Cannot build dependency graph (2 failures):

  1. Circular dependency detected:
     ServiceA -> ServiceB -> ServiceC -> ServiceA
     To fix: break the cycle by introducing an interface or factory.

  2. Missing dependency for UserService.__init__:
     Parameter 'repo' requires type 'UserRepository', but no component
     of that type is registered.
     Did you forget to add @component to UserRepository?
```

---

## Integration Subpackages

### Pytest (`uncoiled.pytest`)

Auto-discovered via `[project.entry-points.pytest11]`. Provides:

1. **`uncoiled_container`** (session-scoped fixture) — users override to configure their container
2. **`inject`** (function-scoped fixture) — `Resolver` with `__getitem__`: `service = inject[UserService]`
3. **`uncoiled_overrides`** (function-scoped fixture) — `OverrideManager` for per-test swaps
4. **`@pytest.mark.uncoiled_override(Type, Replacement)`** — declarative overrides on test functions

### FastAPI (`uncoiled.fastapi`)

Bridges the container into FastAPI's `Depends()` system:

1. **`Inject`** marker for `Annotated[UserService, Inject]` in route signatures
2. **`RequestScopeMiddleware`** — ASGI middleware creating/destroying request scope via `contextvars`
3. **`uncoiled_lifespan(container)`** — factory returning an `asynccontextmanager` for `FastAPI(lifespan=...)`

```python
container = Container()
container.scan("myapp")
app = FastAPI(lifespan=uncoiled_lifespan(container))
app.add_middleware(RequestScopeMiddleware, container=container)

@app.get("/users/{user_id}")
async def get_user(service: Annotated[UserService, Inject]) -> UserResponse: ...
```

---

## pyproject.toml Changes

```toml
[project.optional-dependencies]
yaml = ["pyyaml>=6"]
fastapi = ["fastapi>=0.100"]
all = ["uncoiled[yaml,fastapi]"]

[project.entry-points.pytest11]
uncoiled = "uncoiled.pytest"
```

Add to test dependency group: `pyyaml>=6`, `fastapi>=0.100`, `httpx>=0.27`.

---

## Implementation Order

### Phase 1: Foundation (core DI, no integrations)
1. `_errors.py` — exception hierarchy
2. `_types.py` — Scope enum, sentinels, protocols (Disposable/AsyncDisposable)
3. `_qualifiers.py` — Qualifier annotation
4. `_inspection.py` — `__init__` introspection → `list[DependencySpec]`
5. `_graph.py` — graph builder, Kahn's topological sort, validation
6. `_component.py` — `@component` decorator
7. `_scope.py` — SingletonScope, TransientScope
8. `_lifecycle.py` — init/destroy hook management
9. `_container.py` — Container class
10. `__init__.py` — public API exports

### Phase 2: Configuration
11. `_config/_relaxed.py` — name normalisation
12. `_config/_sources.py` — EnvSource, DotEnvSource, DictSource
13. `_config/_profiles.py` — profile resolution
14. `_config/_binding.py` — `@config_properties` decorator
15. `_config/__init__.py` — config public API
16. Wire config objects as auto-registered components in Container

### Phase 3: Testing Integration
17. `Container.override()` and `Container.fork()`
18. `pytest/__init__.py` — plugin entry point
19. `pytest/_fixtures.py` — container, inject, overrides fixtures
20. `pytest/_overrides.py` — OverrideManager + marker

### Phase 4: Web Integration
21. `_scope.py` — add RequestScope (contextvars-backed)
22. `fastapi/_dependency.py` — Inject marker
23. `fastapi/_middleware.py` — RequestScopeMiddleware
24. `fastapi/_lifespan.py` — lifespan factory

### Phase 5: Polish
25. YamlSource (behind optional dep)
26. `py.typed` marker
27. `__all__` in all public modules

---

## Verification

After each phase, run:
```sh
uv run ty check && uv run ruff check && uv run ruff format --check && uv run pytest
```

Phase 1 tests should cover: simple resolution, singleton/transient scopes, qualifier resolution, optional/collection injection, circular dependency detection, missing dependency errors, ambiguous dependency errors, lifecycle hooks, `scan()` discovery.

Phase 2 tests: layered config precedence, relaxed binding, profile activation, type coercion, config-as-component injection.

Phase 3 tests: override context manager, fork isolation, pytest plugin fixtures.

Phase 4 tests: FastAPI route injection via `Inject`, request scope isolation, lifespan start/stop.
