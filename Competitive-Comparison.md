# Competitive Comparison

Uncoiled targets the same space as three established Python DI libraries: **Dependency Injector**, **Dishka**, and **svcs**. The core differentiator is Spring-style constructor injection — business code has no framework imports or markers in `__init__` signatures.

---

## Feature Matrix

| Feature | Dependency Injector | Dishka | svcs | Uncoiled |
|---------|-------------------|--------|------|----------|
| DI pattern | Explicit wiring | Provider functions | Service locator | Constructor injection |
| Markers on business code | `@inject` + `Provide[T]` | `FromDishka[T]` | `svcs.get(T)` calls | **None** |
| Auto-wiring from `__init__` | No | No | No | **Yes** |
| Eager graph validation | No | No | No | **Yes** (Kahn's algorithm) |
| Aggregated error messages | No | No | No | **Yes** (all failures + suggestions) |
| Singleton scope | Yes | Yes | Yes | Yes |
| Transient scope | Yes | Yes | No | Yes |
| Request scope | Yes | Yes | No | Yes (contextvars) |
| Custom scopes | Yes | Yes | No | Yes (ScopeManager protocol) |
| Config system | Custom providers | None | None | **Layered sources, profiles, relaxed binding** |
| `@config_properties` | No | No | No | **Yes** (Spring Boot style) |
| Type coercion | No | No | No | **Yes** (str, int, float, bool, Path, list) |
| Pytest plugin | No | No | No | **Yes** (fixtures + override marker) |
| `Container.override()` | Yes | No | No | Yes |
| `Container.fork()` | No | No | No | **Yes** |
| FastAPI integration | Yes | Yes | Yes | Yes |
| Async-native lifecycle | No | **Yes** | No | **Yes** (`astart`/`aclose`, `async with`) |
| Cycle detection | No | No | No | **Yes** |
| Minimum Python | 3.7 | 3.10 | 3.10 | 3.12 |

---

## Detailed Comparisons

### vs Dependency Injector

Dependency Injector is the most established Python DI library. It uses an explicit wiring model where you declare a `Container` subclass with `Provider` objects that manually describe the dependency graph:

```python
# Dependency Injector — explicit wiring required
class Container(containers.DeclarativeContainer):
    repo = providers.Singleton(PostgresRepo)
    service = providers.Singleton(UserService, repo=repo)

# Every injection site needs @inject + Provide markers
@inject
def handler(service: UserService = Provide[Container.service]): ...
```

```python
# Uncoiled — auto-wired from __init__ signatures
container = Container()
container.register(PostgresRepo, provides=Repository)
container.register(UserService)
container.start()  # validates graph, instantiates singletons

# Business code has zero framework imports
class UserService:
    def __init__(self, repo: Repository): ...
```

**Trade-offs**: Dependency Injector's explicit wiring gives fine-grained control but scales poorly — every new dependency requires updating the container definition. Uncoiled trades that control for convention-over-configuration: if the type is registered, it's auto-wired.

### vs Dishka

Dishka is async-first and uses provider functions with a `@provide` decorator. It's less boilerplate than Dependency Injector but still requires `FromDishka[T]` markers at every injection site:

```python
# Dishka — provider functions + markers at injection sites
class MyProvider(Provider):
    @provide(scope=Scope.REQUEST)
    def get_repo(self) -> Repository:
        return PostgresRepo()

@router.get("/users")
async def handler(repo: FromDishka[Repository]): ...
```

```python
# Uncoiled — no markers, just Depends() in FastAPI
@app.get("/users")
async def handler(repo: Annotated[Repository, inject_dependency(Repository)]): ...
```

**Trade-offs**: Dishka is async-first by design. Uncoiled now has full async lifecycle support (`astart()`/`aclose()`, `async with container`) but also supports synchronous usage. Dishka's `FromDishka[T]` marker couples every route to the framework, while uncoiled keeps route signatures using standard FastAPI patterns.

### vs svcs

svcs is deliberately minimal (~500 lines) and implements a service locator, not true dependency injection:

```python
# svcs — service locator pattern
registry = svcs.Registry()
registry.register_factory(Repository, PostgresRepo)

def handler(request):
    repo = request.svcs.get(Repository)  # manual lookup
```

```python
# Uncoiled — true DI, no manual lookups
class UserService:
    def __init__(self, repo: Repository):  # injected automatically
        self.repo = repo
```

**Trade-offs**: svcs wins on simplicity — it's easy to understand and has minimal magic. But service locator is an anti-pattern for testability: every consumer must know about the locator. With uncoiled, components are plain classes with typed constructors — fully testable without any framework.

---

## Unique Strengths

1. **Zero markers on business code** — the only Python DI framework where business classes have no framework imports in their constructors
2. **Eager graph validation** — catches missing dependencies, cycles, and scope mismatches at `start()`, not at first request, with actionable suggestions in error messages
3. **Spring-like configuration** — layered sources with relaxed binding, profiles, and `@config_properties` — no Python competitor has this
4. **Auto-injected stdlib types** — `logging.Logger` auto-provided with module-appropriate names; `EnvVar` for environment variables
5. **Generator factories** — sync and async generator factories with automatic cleanup on container close
6. **Complete testing story** — `override()` context manager, `fork()` for isolated child containers, pytest plugin with declarative `@pytest.mark.uncoiled_override` marker
7. **Dependency graph visualisation** — `container.visualise()` renders Mermaid diagrams showing scopes, qualifiers, and auto-provided values
8. **Modern Python** — 3.12+ generics, PEP 561 typing, PEP 649 deferred annotation support

## Lessons from Competitors' Issue Trackers

Real pain points reported by users of existing frameworks, with links to the source issues. These informed uncoiled's design and highlight areas to stay vigilant on.

### dependency-injector

| Pain point | Evidence | Uncoiled status |
|------------|----------|-----------------|
| Request-scoped lifecycle | [#728](https://github.com/ets-labs/python-dependency-injector/issues/728) (52 comments) — can't share one DB session per request; causes deadlocks | Solved: `RequestScope` + `RequestValueProvider` |
| Cython breaks on new Python | [#737](https://github.com/ets-labs/python-dependency-injector/issues/737), [#827](https://github.com/ets-labs/python-dependency-injector/issues/827) — users blocked from upgrading Python | N/A: pure Python, no C extensions |
| Verbose boilerplate | Every class needs `@inject` + `Provide[Container.service]` | Solved: auto-wiring from `__init__` type hints |
| Opaque error messages | [#509](https://github.com/ets-labs/python-dependency-injector/issues/509) — Cython traces don't identify the failed provider | Solved: actionable errors with component name, parameter, and suggestion |
| Circular imports from wiring | [#764](https://github.com/ets-labs/python-dependency-injector/issues/764), [#607](https://github.com/ets-labs/python-dependency-injector/issues/607) | Solved: business code has no DI imports |
| Async generators broken | [#745](https://github.com/ets-labs/python-dependency-injector/issues/745) (17 comments) | Needs verification ([#129](https://github.com/textbook/uncoiled/issues/129)) |
| Maintenance trust | [#791](https://github.com/ets-labs/python-dependency-injector/issues/791) — "this project is dead" | Mitigate with consistent releases |

### dishka

| Pain point | Evidence | Uncoiled status |
|------------|----------|-----------------|
| No pytest integration | [#124](https://github.com/reagento/dishka/issues/124) (16 comments) — most requested feature | Solved: `Resolve` fixture, `@pytest.mark.uncoiled_override` |
| `from __future__ import annotations` breaks resolution | [#375](https://github.com/reagento/dishka/issues/375) (16 comments) | Needs testing ([#130](https://github.com/textbook/uncoiled/issues/130)) |
| PEP 695 generics break annotation analysis | [#550](https://github.com/reagento/dishka/issues/550) | Needs testing ([#131](https://github.com/textbook/uncoiled/issues/131)) |
| Container deadlocks on recursive access | [#317](https://github.com/reagento/dishka/issues/317) (12 comments) | Needs review ([#133](https://github.com/textbook/uncoiled/issues/133)) |
| No container override for testing | [#151](https://github.com/reagento/dishka/issues/151) | Solved: `override()` + `fork()` |
| Linear scope model too rigid | [#296](https://github.com/reagento/dishka/issues/296) | Solved: `ScopeManager` protocol allows custom scopes |

### svcs

| Pain point | Evidence | Uncoiled status |
|------------|----------|-----------------|
| Service locator, not DI | By design — `svcs.get(T)` everywhere | Solved: true constructor injection |
| No auto-wiring | [#109](https://github.com/hynek/svcs/issues/109) | Solved: auto-wired from `__init__` |
| Async/sync confusion | [#21](https://github.com/hynek/svcs/issues/21) — sync `.get()` on async factory returns coroutine | N/A: separate `start()`/`astart()` paths |
| No cycle detection | [#13](https://github.com/hynek/svcs/issues/13) — raw `RecursionError` | Solved: Kahn's algorithm with clear diagnostics |
| Type checker breakage | [#128](https://github.com/hynek/svcs/issues/128), [#151](https://github.com/hynek/svcs/issues/151) | Needs CI coverage ([#132](https://github.com/textbook/uncoiled/issues/132)) |

## Known Gaps

1. **Maturity** — newer than all three competitors; less production battle-testing
2. **Python version** — requires 3.12+, which excludes some environments
