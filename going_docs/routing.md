# Router

- [Introduction](#introduction)
- [Basic routing](#basic-routing)
- [Route types](#route-types)
- [Route to controller](#route-to-controller)
- [Controller structure](#controller-structure)
- [Naming routes](#naming-routes)
- [Route parameters](#route-parameters)
- [Middleware on routes](#middleware-on-routes)
- [Route groups](#route-groups)
- [Checked when the app starts](#checked-when-the-app-starts)
- [DI Container](#di-container)
- [Controller lifecycle](#controller-lifecycle)


## Introduction

The Going web router wraps Go's `http.ServeMux` with Laravel-style features: route groups, path parameter extraction, named routes, middleware chaining, a DI container, and a controller lifecycle with before/after action hooks.


## Basic routing

In your routes folder (e.g. `routes/web.go`):

```go
webrouter.Get("/hello", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprint(w, "Hello world")
})
```


## Route types

The router supports all standard HTTP methods:

```go
webrouter.Get(path, handler, methodName...)
webrouter.Post(path, handler, methodName...)
webrouter.Put(path, handler, methodName...)
webrouter.Delete(path, handler, methodName...)
webrouter.Patch(path, handler, methodName...)
webrouter.Options(path, handler, methodName...)
```


## Route to controller

You can direct a route to a controller method:

```go
func Webrouter() *customrouter.MyRouter {
    webrouter := customrouter.NewMyRouter()
    var homeController = HomeController{}

    webrouter.Get("/{$}", homeController.Home).Name("home.front")
    return webrouter
}
```

`/{$}` is the front page, and nothing else. A path that ends with a slash matches everything under it, so `/` alone would show the front page for every address without a route of its own, also a misspelt one. Use it for your own "not found" page.

When a `methodName` is provided as the last argument, the router uses reflection-based controller dispatch with DI and lifecycle hooks:

```go
webrouter.Get("/{$}", homeController, "Home").Name("home.front")
```


## Controller structure

Controllers embed `BaseController` which provides before/after action hooks:

```go
package controller

import "github.com/nicklasjeppesen/going_internal/super/customrouter"

type HomeController struct {
    ControllerBase
}

func (c *HomeController) Home(r request.Requestbase) Result {
    return Response.Print("Hello from Home")
}
```

The framework automatically resolves controller dependencies via the DI container and injects parameters into action methods using reflection. See [Controller lifecycle](#controller-lifecycle) for details.


## Naming routes

You can add a name to a route for URL generation later:

```go
webrouter.Get("/{$}", homeController.Home).Name("home.front")
```

Using named routes in the ORM:

```go
users := models.User{}.DB(ctx).AddRoutes("home").Get()
```

See the [Database](db.md) section for more details on using named routes with the ORM.


## Route parameters

Add path parameters with curly braces:

```go
webrouter.Get("/call/room/{roomId}", videoCallController.Show)
```

The controller receives the parameter via reflection:

```go
func (c *VideoCallController) Show(request Request, roomId string) Result {
    user := new(db.User).DB(request.R.Context()).
        Where("id", request.Auth().UserIdAsString()).
        First()

    return Response.PrintJson(map[string]any{"room": roomId, "user": user.ToJson()})
}
```

**Important**: Path parameters are passed in the order they have in the URL, not by name. For `/rooms/{roomId}/users/{userId}` the method must take the room first and then the user.

A method takes all the parameters of its path, or none of them. With none, it reads them by name:

```go
// /rooms/{roomId}/users/{userId}
func (c *RoomUserController) Show(request Request) Result {
    roomID, userID := request.ParamInt64("roomId"), request.ParamInt64("userId")
    return Response.PrintJson(map[string]int64{"room": roomID, "user": userID})
}
```

The app doesn't start with a method that takes only some of them, see [Checked when the app starts](#checked-when-the-app-starts).

A parameter that ends with `...` is the rest of the path, slashes included: `/files/{path...}` gives `reports/2026/may.pdf` for `/files/reports/2026/may.pdf`. Before v0.1.30 the method got an empty text.


## Middleware on routes

Add middleware to a single route using `.AddMiddleware()`:

```go
webrouter.Get("/protected", loginController.Protected).AddMiddleware(middleware.JWTMiddleware)
```

Chain multiple middlewares:

```go
webrouter.Get("/admin", adminController.Index).
    AddMiddleware(middleware.JWTMiddleware).
    AddMiddleware(middleware.RateLimit(60, time.Minute, middleware.ByUser))
```


## Route groups

For adding prefixes or middleware to large groups of URLs, create route group functions and register them.

Create a new route file and define a function returning `*customrouter.MyRouter`:

```go
func mapSampleRoute() *customrouter.MyRouter {
    return webrouter.Samplerouter().
        AddmiddlewareGroup(middleware.WebMiddlewareGroup()).
        Addmiddleware(middleware.JWTMiddleware).
        Addprefix("/sample")
}
```

Register all route groups in your route service provider:

```go
type RouteServiceProvider struct{}

func (route *RouteServiceProvider) Map(r *http.ServeMux) {
    mapwebRoute().RegisterRoutes(r)
    mapSampleRoute().RegisterRoutes(r)
}
```

You can also use the `Group()` method to create sub-routers with path prefixes:

```go
func SampleRouter() *customrouter.MyRouter {
    r := customrouter.NewMyRouter()

    api := r.Group("/api")
    api.Middleware(middleware.JWTMiddleware)
    api.Get("/users", userController.Index)
    api.Get("/users/{id}", userController.Show)

    return r
}
```

- **The middleware of a group is for all its routes**, no matter whether they are added before or after `Middleware()`. A route that must be open goes outside the group. `Addprefix` works on the routes already there too.
- **Groups can be nested.** The inner group gets the prefix and the middleware of the outer one: `r.Group("/api").Group("/v1")` is `/api/v1`.
- **A prefix without a slash in front gets one.** `Group("api")` is the same as `Group("/api")`.

**Before v0.1.30** a group's middleware skipped the routes added above it, `Addprefix` did nothing for them, and `Group("/api").Group("v1")` was `/apiv1`. Look through your groups when you upgrade: a route can be behind a login now that wasn't before.


## Checked when the app starts

The app doesn't start with a route that can't work (from v0.1.30). The message lists every mistake, and where the route was registered:

```
customrouter: 1 mistake(s) in the routes:
  DELETE /posts/{post}/comments/{id}: *controller.CommentController.Destroy takes 1 value(s) from the path, which has 2: [post id]. They are given in that order, so it would get {post} first. Take them all, or none and read them with r.Param("id")
    registered at /app/routes/web.go:24
```

These are mistakes:

- **The method takes another number of parameters than the path has.** Before, `Destroy` above got the id of the post, and deleted the wrong comment.
- **It has a parameter the router can't fill in.** See the list in [Request](request.md#supported-parameter-types).
- **It returns something that can't be sent.** See [Response](response.md#what-an-action-can-return).
- **A hook has `Only` or `Except` with a method the controller doesn't have**, so it would never run, or run where it shouldn't.

A test that calls `RegisterRoutes` finds them before you deploy:

```go
func TestRoutes(t *testing.T) {
    routes.Webrouter().RegisterRoutes(http.NewServeMux())
}
```


## DI Container

Going includes a dependency injection container for resolving controller dependencies automatically.

### Register dependencies

Create a container and register your services:

```go
container := customrouter.NewContainer()

// Register a service - the return type becomes the key
container.Register(func() *services.UserService {
    return services.NewUserService()
})

// Register another service
container.Register(func() *services.MailService {
    return services.NewMailService()
})
```

### Use with router

Wire the container into your router:

```go
webrouter.UseContainer(container)
```

### Resolve in controllers

When a controller has a `Loader()` method, the framework resolves its parameters from the container:

```go
type UserController struct {
    ControllerBase
    userService *services.UserService
}

func (c *UserController) Loader(userService *services.UserService, mailService *services.MailService) *UserController {
    // Services are injected by the DI container
    c.userService = userService
    return c
}

func (c *UserController) Index(r request.Requestbase) func(http.ResponseWriter, *http.Request) {
    users := c.userService.GetAll()
    return response.NewResponse().PrintJson(users)
}
```

The container uses a singleton pattern - dependencies are created once and cached for subsequent resolutions.


## Controller lifecycle

Controllers support before/after action hooks, inspired by Rails:

### Before actions

```go
type AdminController struct {
    ControllerBase
}

func (c *AdminController) Loader() *AdminController {
    c.AddBeforeAction(c.requireLogin)
    return c
}

// requireLogin returns true to continue and false to stop. When it stops, it
// must write the reply itself.
func (c *AdminController) requireLogin(r request.Requestbase) bool {
    if _, err := r.Auth().ID(); err != nil {
        http.Error(r.W, "Log in first", http.StatusUnauthorized)
        return false
    }
    return true
}
```

Add the hooks in `Loader()`, and register the route with the controller and the method name; a route to `adminController.Index` runs no hooks:

```go
webrouter.Get("/admin", new(AdminController), "Index")
```

**Before v0.1.30** a controller without `new` or `&`, such as `AdminController{}`, ran no hooks either. A login check in a hook was skipped.

### After actions

```go
func (c *AdminController) Loader() *AdminController {
    c.AddAfterAction(func(r request.Requestbase) {
        // Runs after the action method
        log.Println("Request completed")
    })
    return c
}
```

### Filtering with Only/Except

Restrict hooks to specific action methods:

```go
// Only run for these actions
c.AddBeforeAction(c.requireLogin).Only("Index", "Show")

// Run for all actions except Login
c.AddAfterAction(func(r request.Requestbase) {
    log.Println("Action completed")
}).Except("Login")
```

The controller must have the methods you name. A misspelt name stops the app when it starts, see [Checked when the app starts](#checked-when-the-app-starts). That also goes for hooks that several controllers share.
