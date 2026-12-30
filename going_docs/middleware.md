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

Without a login, a browser is sent to the route named `login`. Give your login page that name. Other callers, such as `fetch`, get 401. See [Security](security.md#login-tokens).

### CsrfMiddleware
For GET requests, generates a CSRF token and sets it as a cookie + context. For POST/PUT/DELETE, validates the token from the cookie against the form body or JSON payload:

```go
webrouter.Post("/submit", controller.Submit).AddMiddleware(middleware.CsrfMiddleware)
```

### Cors
Lets pages from other sites call your app: it sets the CORS headers when the `Origin` header is one of the allowed origins. `Cors` takes the next handler and the origins, so wrap it in a middleware of your own:

```go
func AllowFrontend(next request.Handler) request.Handler {
    return stdlibmiddleware.Cors(next, []string{"http://localhost:3000"})
}
```

```go
api := webrouter.Group("/api").Middleware(middleware.AllowFrontend, middleware.JWTMiddleware)
api.Put("/data/{id}", dataController.Update)
```

Before some requests, such as a `PUT` or a `POST` with JSON, the browser asks for permission with an `OPTIONS` request (a preflight). It goes through the middleware of the route the real request is for, and `Cors` answers it. Your method doesn't run, and you don't have to add an `Options` route.

- **Put `Cors` before the login check.** The browser sends no cookies with the question, so `JWTMiddleware` would answer 401.
- **Write each origin in full**, such as `https://app.example.com`. `*` is not a wildcard.
- **Before v0.1.30** the question got 405 and never reached `Cors`, so only simple requests worked from other sites.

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

The middleware of a group is for all its routes, also those added before `Middleware()` is called (from v0.1.30). A route that must be open goes outside the group. See [Route groups](routing.md#route-groups).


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
        Middleware(middleware.WebMiddlewareGroup()...)
}

// Define the sample route
func mapSampleRoute() *customrouter.MyRouter {
    return webrouter.Samplerouter().
        Middleware(middleware.WebMiddlewareGroup()...).
        Middleware(middleware.JWTMiddleware).
        Addprefix("/sample")
}
```

`Middleware()` takes one or more, and the `...` after a group gives it all of them. `AddmiddlewareGroup()` and `Addmiddleware()` are older names for the same. They still work, but are deprecated from v0.1.32.
