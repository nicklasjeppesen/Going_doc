# Middleware

- [Introduction](#introduction)
- [Middleware type](#middleware-type)
- [Creating a middleware](#creating-a-middleware)
- [Built-in middleware](#built-in-middleware)
- [Middleware on route](#middleware-on-route)
- [Middleware groups](#middleware-groups)
- [Register middleware](#register-middleware)


## Introduction

This section describes how to use the middleware functionality in Going. Middleware follows the convention of wrapping request handlers to add cross-cutting concerns like authentication, CSRF protection, and CORS.


## Middleware type

Going defines middleware as a function that takes a `request.Handler` and returns a `request.Handler`:

```go
type Middleware func(request.Handler) request.Handler
```

A `MiddlewareGroup` is a slice of middleware:

```go
type MiddlewareGroup []Middleware
```

You can create a middleware group with `Chain()`:

```go
group := middleware.Chain(
    middlewareOne,
    middlewareTwo,
    middleware.CsrfMiddleware,
)
```


## Creating a middleware

Create a middleware by wrapping the request handler:

```go
package middleware

import "github.com/nicklasjeppesen/going_internal/super/request"

func LoggingMiddleware(next request.Handler) request.Handler {
    return func(req *request.Requestbase) {
        // Action before reaching the handler
        log.Printf("Request: %s %s", req.R.Method, req.R.URL.Path)

        next(req)

        // Action after the request is handled
    }
}
```

Middleware can be placed anywhere, but is recommended to be placed at `app/http/middleware/`.


## Built-in middleware

Going provides several built-in middleware in the `super/middleware` package:

### JWTMiddleware
Reads the session cookie, verifies the JWT, and injects the user ID into the request context:

```go
webrouter.Get("/protected", controller.Protected).AddMiddleware(middleware.JWTMiddleware)
```

### CsrfMiddleware
For GET requests, generates a CSRF token and sets it as a cookie + context. For POST/PUT/DELETE, validates the token from the cookie against the form body or JSON payload:

```go
webrouter.Post("/submit", controller.Submit).AddMiddleware(middleware.CsrfMiddleware)
```

### Cors
Sets CORS headers if the `Origin` header matches an allowed origin. Handles OPTIONS preflight requests. `Cors` takes the next handler and the origins, so wrap it in a middleware of your own:

```go
func AllowFrontend(next request.Handler) request.Handler {
    return stdlibmiddleware.Cors(next, []string{"http://localhost:3000"})
}
```

```go
webrouter.Get("/api/data", controller.Data).AddMiddleware(middleware.AllowFrontend)
```

### RateLimit
Allows a number of requests per time window; more get 429 Too Many Requests. See [Security](security.md#rate-limiting):

```go
webrouter.Post("/login", loginController.Login).
    AddMiddleware(middleware.RateLimit(10, 10*time.Minute, middleware.ByIPAndFormValue("email")))
```

### PanicRecovery
Catches panics and renders a rich error page in debug mode, or a plain "Internal Server Error" in production. It wraps an `http.Handler`, not a single route, and `app.Start()` adds it to the whole app, so you don't have to do anything. The panic is [logged](logging.md#panics) with its stack trace. `SecurityHeaders` is added the same way, see [Security](security.md#security-headers).


## Middleware on route

Attach middleware to a single path using `.AddMiddleware()`. You can chain multiple middlewares:

```go
func SampleRouter() *customrouter.MyRouter {
    SampleRouter := customrouter.NewMyRouter()

    SampleRouter.Get("/nicklas", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprint(w, "passed")
    }).AddMiddleware(middleware.AllowFrontend)

    SampleRouter.Get("/data/{id}/{name}", sampleController.GetData).
        AddMiddleware(middleware.LoggingMiddleware).
        AddMiddleware(middleware.JWTMiddleware)

    return SampleRouter
}
```


## Middleware groups

Define reusable middleware groups, recommended at `app/http/middleware/groups.go`:

```go
package middleware

import (
    stdlibmiddleware "github.com/nicklasjeppesen/going_internal/super/middleware"
)

func WebMiddlewareGroup() stdlibmiddleware.MiddlewareGroup {
    return stdlibmiddleware.Chain(
        LoggingMiddleware,
        stdlibmiddleware.CsrfMiddleware,
    )
}
```

Give part of a router a prefix and its own middleware with `Group()` and `Middleware()`:

```go
api := SampleRouter.Group("/api").Middleware(middleware.JWTMiddleware)
api.Get("/one", sampleController.One).AddMiddleware(middleware.LoggingMiddleware)
api.Get("/two", sampleController.Two)
```


## Register middleware

Register middleware on the router in `app/providers/routeservice.go`:

```go
type RouteServiceProvider struct{}

func (route *RouteServiceProvider) Map(r *http.ServeMux) {
    // register the general Web provider
    mapwebRoute().RegisterRoutes(r)

    // register new route group
    mapSampleRoute().RegisterRoutes(r)
}

// Define the "web" route
func mapwebRoute() *customrouter.MyRouter {
    return webrouter.Webrouter().
        AddmiddlewareGroup(middleware.WebMiddlewareGroup())
}

// Define the sample route
func mapSampleRoute() *customrouter.MyRouter {
    return webrouter.Samplerouter().
        AddmiddlewareGroup(middleware.WebMiddlewareGroup()).
        Addmiddleware(middleware.JWTMiddleware).
        Addprefix("/sample")
}
```
