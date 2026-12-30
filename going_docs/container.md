# Dependency Injection Container

- [Introduction](#introduction)
- [Creating a container](#creating-a-container)
- [Registering services](#registering-services)
- [Factories with arguments](#factories-with-arguments)
- [Resolving by hand](#resolving-by-hand)
- [Using with the router](#using-with-the-router)
- [Resolving in controllers](#resolving-in-controllers)
- [Singleton pattern](#singleton-pattern)
- [Event listeners](#event-listeners)


## Introduction

Going includes a dependency injection (DI) container that automatically resolves controller dependencies. This follows a singleton pattern where services are created once and cached for subsequent resolutions.


## Creating a container

```go
import "github.com/nicklasjeppesen/going_internal/super/customrouter"

container := customrouter.NewContainer()
```


## Registering services

Register services by providing a factory function. Its return type becomes the key for resolution:

```go
// Register a user service
container.Register(func() *services.UserService {
    return services.NewUserService()
})

// Register a mail service
container.Register(func() *services.MailService {
    return services.NewMailService()
})

// Register a cache service
container.Register(func() *cache.Cache {
    return cache.NewRedisCache()
})
```

A factory must return exactly one value. Registering the same type again replaces its binding.


## Factories with arguments

A factory can take parameters, like a controller's `Loader`. Each parameter is resolved from the container by its type, so a service gets what it depends on without you wiring it by hand:

```go
container.Register(func() *service.Store { return service.Default() })
container.Register(func(store *service.Store) todo.Repository {
    return infrastructure.NewTodoRepository(store)
})
container.Register(func(todos todo.Repository, publisher events.Publisher) *todo.Commands {
    return &todo.Commands{Todos: todos, Events: publisher}
})
```

The order of the `Register` calls doesn't matter: nothing is built until a type is resolved. At that point the container builds what the factory needs first, then calls the factory. Each value is built once and shared (see [Singleton pattern](#singleton-pattern)).

Wiring mistakes panic the first time the binding is resolved, normally at startup when the router resolves the Loaders:

- **A parameter type that isn't registered.** The message names the factory's return type, the missing type and the chain that led there, for example `the factory for todo.Repository needs *service.Store (param 0), which is not registered (chain: *todo.Commands → todo.Repository → *service.Store)`.
- **A cycle.** When A needs B and B needs A, the message lists the chain: `dependency cycle: A → B → A`. That goes for parameters, and for factories that call `Resolve` themselves. Before v0.1.31 the app hung in the last case, without a message.

The container is safe for concurrent use. Each factory runs once even when many goroutines resolve the same type at the same time, and a factory that needs another binding doesn't deadlock.


## Resolving by hand

Code that isn't a controller can ask the container directly:

```go
todos := customrouter.Resolve[todo.Repository](container) // panics when nothing is registered for it

value, ok := container.Resolve(reflect.TypeFor[todo.Repository]()) // false when nothing is registered
```

`container.Resolve(t reflect.Type) (reflect.Value, bool)` is also what `events.WithResolver` uses (see [Event listeners](#event-listeners)).


## Using with the router

Wire the container into your router:

```go
webrouter := customrouter.NewMyRouter()
webrouter.UseContainer(container)
```

For WebSocket routers:

```go
socketRouter := socket.NewSocketRouter()
socketRouter.UseContainer(container)
```


## Resolving in controllers

When a controller has a `Loader()` method, the framework resolves its parameters from the container:

```go
type UserController struct {
    customrouter.BaseController
    userService *services.UserService
    mailService *services.MailService
}

// The Loader method is called before any action method
// Parameters are resolved from the DI container
func (c *UserController) Loader(userService *services.UserService, mailService *services.MailService) *UserController {
    c.userService = userService
    c.mailService = mailService
    return c
}

func (c *UserController) Store(r request.Requestbase) {
    // Use injected services
    user := c.userService.Create(r.R.FormValue("email"))
    c.mailService.SendWelcomeEmail(user.Email)
}
```

The `Loader` method must return a pointer to the controller (or a compatible type). The framework calls this method before any action, ensuring services are available.


## Singleton pattern

The container uses a singleton pattern:

1. First resolution: The factory function is called, the result is cached
2. Subsequent resolutions: The cached instance is returned

This means all controllers that depend on the same service will share the same instance. If you need per-request instances, consider creating factory methods within the service itself.

```go
// This creates ONE instance that is reused
container.Register(func() *services.UserService {
    return services.NewUserService()
})
```


## Event listeners

A dispatcher created with `events.WithResolver(container)` resolves the parameters of listener factories from the container, the way the router resolves a `Loader`:

```go
dispatcher := events.New(events.WithResolver(container))

// func LogTodoCompleted(todos todo.Repository) func(context.Context, model.TodoCompleted) error
events.On(dispatcher, listeners.LogTodoCompleted)
```

See [Events: listener factories](events.md#listener-factories).
