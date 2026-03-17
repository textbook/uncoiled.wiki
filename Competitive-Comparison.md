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
| Async-native lifecycle | No | **Yes** | No | Partial (helpers exist, #61) |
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

**Trade-offs**: Dishka is stronger on async-native design — its entire lifecycle is async. Uncoiled's Container currently lacks `__aenter__`/`__aexit__` (tracked in #61). However, Dishka's `FromDishka[T]` marker couples every route to the framework, while uncoiled keeps route signatures using standard FastAPI patterns.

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
2. **Eager graph validation** — catches missing dependencies and cycles at `start()`, not at first request, with actionable suggestions in error messages
3. **Spring-like configuration** — layered sources with relaxed binding, profiles, and `@config_properties` — no Python competitor has this
4. **Complete testing story** — `override()` context manager, `fork()` for isolated child containers, pytest plugin with declarative `@pytest.mark.uncoiled_override` marker
5. **Modern Python** — 3.12+ generics, PEP 561 typing, PEP 649 deferred annotation support

## Known Gaps

1. **Async lifecycle** — Container lacks `__aenter__`/`__aexit__` and async `start()`/`close()` (#61)
2. **Maturity** — newer than all three competitors; less production battle-testing
3. **Python version** — requires 3.12+, which excludes some environments
