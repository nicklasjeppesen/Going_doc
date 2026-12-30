# Going Documentation

Documentation for the Going web framework - a fullstack Go framework.

## Getting Started

Going is built on top of Go's standard library and provides an opinionated, convention-over-configuration approach to building Go web applications.

## Documentation

| File | Description |
|------|-------------|
| [Application layers](going_docs/layers.md) | Folder layout: db, mixins, model, domain commands, infrastructure, listeners, DI |
| [Authentication](going_docs/authentication.md) | JWT-based login, logout, and user sessions |
| [CLI Commands](going_docs/cli.md) | The `art` tool: `make:` commands, migrations, `check`, `route:list`, updating Going, encryption key |
| [Collections](going_docs/collections.md) | Generic `Collection[T]` type |
| [Concerns / Mixins](going_docs/concerns.md) | Composition patterns and polymorphic associations |
| [DI Container](going_docs/container.md) | Dependency injection for controllers |
| [Database / ORM](going_docs/db.md) | ActiveRecord ORM, casts, queries, soft delete, pagination |
| [Events](going_docs/events.md) | Domain event dispatcher, listeners, publishing |
| [Jobs](going_docs/jobs.md) | Background jobs, at an interval or at fixed times |
| [Logging](going_docs/logging.md) | `slog`, `LOG_FORMAT` and `LOG_LEVEL`, slow queries, panics |
| [Middleware](going_docs/middleware.md) | HTTP middleware and middleware groups |
| [Migration](going_docs/migration.md) | Database migrations (SQLite, PostgreSQL) |
| [Relationships](going_docs/relationships.md) | BelongsTo, HasOne, HasMany, BelongsToMany, Polymorphic |
| [Request](going_docs/request.md) | Request handling and reflection-based parameter injection |
| [Response](going_docs/response.md) | Response builder, JSON, redirects, flash data, error responses |
| [Routing](going_docs/routing.md) | Router, route groups, DI, controller lifecycle |
| [Schema Builder](going_docs/schema.md) | Prototype: writes `CREATE TABLE` statements from a `Blueprint` |
| [Security](going_docs/security.md) | Login tokens, password hashing, cookies, CSRF, rate limiting, headers |
| [WebSocket](going_docs/socket.md) | Hub-based WebSocket architecture with rooms |
| [Validation](going_docs/validation.md) | Input validation with custom error messages |
| [Views](going_docs/view.md) | Server-side templates and Inertia.js |

## Architecture

Going follows a Laravel/Rails-inspired MVC architecture:

1. **Entry point**: `app.NewApp()` creates the app, loads env, initializes the scheduler
2. **Routing**: `customrouter.NewMyRouter()` with `Group()`, `Middleware()`, `Get/Post/etc()`
3. **DI Container**: `customrouter.NewContainer()` with `Register()` and `UseContainer()`
4. **Controllers**: Structs with `Loader()` for DI, action methods with automatic parameter injection
5. **ORM**: `ActiveRecord[T]` models with chainable queries and relationships
6. **Validation**: `go-playground/validator` with `rules.json` for custom messages
7. **Response**: `Response.PrintJson()`, `Response.Redirect()`, `Fail.StatusNotFound()`
8. **Auth**: Cookie-based JWT with bcrypt password hashing
9. **WebSocket**: Hub-based architecture with rooms and event routing
10. **Background Jobs**: Scheduler that runs jobs at an interval or at fixed times, with overlap prevention
11. **Domain Events**: Publish/subscribe dispatcher for DDD side effects, recorded on models and published by commands
12. **Logging**: `log/slog`, as plain text or JSON, with slow queries and panics
13. **CLI**: `art`, a Cobra-based tool that generates code, runs migrations, checks the app, shows its routes and updates Going
14. **Views**: Dual view system - Inertia.js or server-side Go templates
