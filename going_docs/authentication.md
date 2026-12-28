# Authentication

- [Introduction](#introduction)
- [Register user](#register-user)
- [Login](#login)
- [Logout](#logout)
- [Get Authenticated user](#get-authenticated-user)


## Introduction

Going supports basic authentication with JWT-based session tokens and bcrypt password hashing. The auth system is built into the `super/auth` package and works with the middleware layer.


## Register user
For registering a new user, make a POST request to the server. Use `security.HashPassword()` to hash the password before storing it.

```go
// Post method for registering a new user
func (register *RegisterController) Register(r Request) Result {
    user := new(models.User).DB(r.R.Context())
    user.Name = r.R.FormValue("name")
    user.Email = r.R.FormValue("email")
    user.Password = security.HashPassword(r.R.FormValue("password"))
    if _, err := user.Save(); err != nil {
        return Fail.StatusInternalServerError("Could not create the account")
    }
    return Response.Redirect("/login")
}
```



## Login
For login, create a POST form with email and password, and send a request to the server.

The `auth.Auth` struct handles the authentication flow: it looks up the user by email, verifies the password hash, and sets the login cookie: a JWT bound to a session id in `users.sessiontoken`. It needs a `users` table with the columns `email`, `password` and `sessiontoken`. See [Security](security.md) for the token and the cookie.

```go
// Post action for login
func (login *LoginController) Login(r Request) Result {
    auth := r.Auth()
    auth.Email = r.R.FormValue("email")
    auth.Password = r.R.FormValue("password")

    if !auth.Attempt() {
        return Response.WithErrors(map[string]string{
            "email": "Wrong email or password",
        }).Back()
    }
    return Response.Redirect("/protected")
}
```

Give the same message for an unknown email and a wrong password, so the form doesn't tell which emails have an account. `Attempt()` takes the same time in both cases.

## Logout

Call `Logout()` on the auth struct, and make the route a POST, so a link or an image on another site can't log the user out:

```go
webrouter.Post("/logout", loginController.Logout).Name("logout")
```

```go
// Post action for logout
func (login *LoginController) Logout(r Request) Result {
    r.Auth().Logout()
    return Response.Redirect("/login")
}
```

`Logout()` clears `users.sessiontoken` and deletes the login and CSRF cookies. Every login token issued before stops working, so the user is **logged out on all devices**, and a copied token can't be used either. The route doesn't need `JWTMiddleware`: without it the user is read from the login cookie.

`security.Logout(w)` only deletes the cookies in this browser. The token stays valid until it expires, so use `r.Auth().Logout()`.

## Get Authenticated user

To get the authenticated user, add the `JWTMiddleware` to your route. This middleware reads the session cookie, verifies the JWT, extracts the user ID, and injects it into the request context.

```go
webrouter.Get("/protected", loginController.Protected).AddMiddleware(middleware.JWTMiddleware)
```

Now you can get the id of the authenticated user in the controller:

```go
func (home *HomeController) Index(request Request) Result {
    userID, err := request.Auth().ID()
    if err != nil {
        return Fail.StatusUnauthorized("Log in first")
    }
    return Response.PrintJson(map[string]int64{"userId": userID})
}
```

`ID()` returns an error when nobody is logged in. `UserIdAsString()` gives the same id as text, and `""` when nobody is logged in.

You can then use this ID to fetch the full user from the database:

```go
func (c *VideoCallController) Show(request Request) Result {
    user := new(db.User).DB(request.R.Context()).
        Where("id", request.Auth().UserIdAsString()).
        First()
    return Response.PrintJson(user)
}
```
