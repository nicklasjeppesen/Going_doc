# Security

- [Introduction](#introduction)
- [The app key](#the-app-key)
- [Passwords](#passwords)
- [Login tokens](#login-tokens)
  - [Your own tokens](#your-own-tokens)
- [Random tokens](#random-tokens)
- [Cookies](#cookies)
- [CSRF](#csrf)
- [Rate limiting](#rate-limiting)
- [Security headers](#security-headers)
- [Request size](#request-size)
- [Static files](#static-files)
- [Secrets in the database and in JSON](#secrets-in-the-database-and-in-json)


## Introduction

This page describes the security tools in Going: what happens by itself, and what you have to turn on. For login step by step, see [Authentication](authentication.md).

| Protection | On by default? |
|------------|----------------|
| Security headers | Yes, in `app.Start()` |
| Limit on the request size | Yes, 10 MB |
| Encrypted session cookie | Yes |
| CSRF check | No, add `CsrfMiddleware` |
| Login on a route | No, add `JWTMiddleware` |
| Rate limiting | No, add `RateLimit` |


## The app key

`APP_KEY` in `.env` signs the login tokens, and signs and encrypts the session cookie. Make a random one for each environment:

```bash
openssl rand -hex 32
```

- **The app doesn't start without it.** `app.Start()` stops with `APP_KEY is not set`. Code that runs without `Start()`, such as a test, gets a random key that lasts until the process ends.
- **A comment isn't a key.** `APP_KEY= # my key` is read as the key `# my key`, so Going treats a key that starts with `#` as missing.
- **Before v0.1.22** an app without `APP_KEY` started with an empty key, or with the comment as the key. Anyone could then make a valid login token or session cookie. Check the key in `.env` when you upgrade.
- **Never commit it**, and never use the same key in development and production.
- **Changing it logs everyone out**, since all tokens and session cookies stop working.

The key for [encrypted columns](db.md#encryption) is a different one, `DB_ENCRYPTION_KEYS`.


## Passwords

Passwords are hashed with bcrypt (cost 10). Hash the password before you save it:

```go
import "github.com/nicklasjeppesen/going_internal/super/security"

user.Password = security.HashPassword(password)
```

`auth.Attempt()` checks it at login. It doesn't know about [soft deleted](db.md#soft-delete) users, so check that yourself. To check a password yourself, for example before the user changes it:

```go
if !security.CheckPasswordhash(currentPassword, user.Password) {
    return Response.WithErrors(map[string]string{"password": "Wrong password"}).Back()
}
```

A password can have any length. bcrypt itself only takes 72 bytes, so Going hashes a longer one with SHA-256 first. Still set a maximum in your validation, such as `max=200`, so nobody can send you megabytes to hash.

**Before v0.1.22** `HashPassword` returned an empty string for a password over 72 bytes, and the user could never log in. Find those accounts, and let them choose a new password:

```sql
SELECT id, email FROM users WHERE password = '';
```

When you write your own login and find no user with the email, call `security.CheckPasswordAgainstNothing(password)` before you answer. It takes as long as a real check, so nobody can tell from the time which emails have an account. `auth.Attempt()` does this for you.


## Login tokens

`auth.Attempt()` makes a JWT, signed with `APP_KEY` (HS256), and puts it in a cookie. The token holds the user's id and a session id, and is valid for 24 hours.

The session id is also saved in `users.sessiontoken`. `JWTMiddleware` compares the two on every request:

| The request has | `JWTMiddleware` |
|-----------------|-----------------|
| No login cookie, from a browser showing a page | Redirects to the route named `login` |
| No login cookie, from anything else, or no route is named `login` | Answers 401 |
| An invalid, expired or logged out token | Answers 401 |
| A valid token | Continues, and `r.Auth().ID()` gives the user's id |

**Before v0.1.30** a user without a login cookie was sent back to the page they came from. When that page needed a login too, the browser went round in a loop. Name your login page when you upgrade: `.Name("login")`.

`r.Auth().Logout()` clears `users.sessiontoken`, so every token the user has stops working, on all devices. See [Logout](authentication.md#logout).

`JWTMiddleware` only checks **who** the user is. Check in the action, or in the query, that the user is allowed to see the row:

```go
invoice := new(db.Invoice).DB(r.R.Context()).
    Where("id", id).
    Where("user_id", r.Auth().UserIdAsString()).
    First()
```

### Your own tokens

`JWTService` makes and checks tokens directly, for example for an API:

```go
service := security.NewJWTService()

token, err := service.GenerateForSession(user.Id, user.SessionToken)

_, claims, err := service.Verify(token)
if err != nil {
    return Fail.StatusUnauthorized("Invalid token")
}
userID, sessionID := claims.Subject, claims.SessionID
```

- `Verify` checks the signature and the expiry, but **not** whether the user has logged out. Ask `auth.SessionValid(ctx, userID, sessionID)` as well.
- `Generate(id)` makes a token without a session id. `JWTMiddleware` rejects it, and you can't withdraw it before it expires.
- The 24 hours can't be changed.
- Anyone can read what is in a JWT. It is signed, not encrypted.


## Random tokens

`security.GenerateToken()` returns 32 random bytes as text, safe to put in a URL. Use it for a password reset or an invitation:

```go
token := security.GenerateToken()
```

Save only a hash of the token (SHA-256 is fine for a random token), let it work once, and give it a short life.


## Cookies

| Cookie | Holds | Lifetime | `HttpOnly` | `Secure` | `SameSite` |
|--------|-------|----------|------------|----------|------------|
| Login (`session_token`) | The JWT | 24 hours | Yes | Yes | `Lax` |
| CSRF (`csrf_token`) | The CSRF token | 1 hour | No | Yes | `Strict` |
| Session (`session_info`) | Errors, old input and flash data | 30 days, but the data is removed once it is shown | Yes | Yes, unless `APP_URL` starts with `http://` | `Lax` |

The browser only sends a `Secure` cookie over https. Most browsers make an exception for `http://localhost`.

For a cookie of your own, set the same flags:

```go
http.SetCookie(r.W, &http.Cookie{
    Name:     "theme",
    Value:    "dark",
    Path:     "/",
    MaxAge:   30 * 24 * 60 * 60,
    HttpOnly: true,
    Secure:   true,
    SameSite: http.SameSiteLaxMode,
})
```


## CSRF

`CsrfMiddleware` stops another site from sending a form to your app in the user's name. Add it to the middleware group of your web routes, see [Middleware](middleware.md#middleware-groups).

On `GET`, `HEAD`, `OPTIONS` and `QUERY` it makes a token. On every other method the request must send the token back, or it gets 401:

- **Forms:** put `{{ csrf_token . }}` inside the form. It writes the hidden field.
- **JavaScript:** send `csrf_token` as a field in the JSON or form body. A header isn't read.

  ```js
  fetch("/messages", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ csrf_token: token, text: "Hello" }),
  });
  ```

- **`DELETE`:** send the token in a JSON body. Go doesn't read a form body on `DELETE`.

Two things to know:

- **The cookie lasts one hour** from the first page, and it isn't extended. A form that is sent later gets 401. The starter template has a small middleware, `CsrfCookieMiddleware`, that extends it to 12 hours every time a page is opened. Before v0.1.30 it was also needed because the cookie had no `Path`, so a form on `/admin/users/new` couldn't post to `/logout`.
- **An action must not change anything on `GET`**, since `GET` isn't checked.


## Rate limiting

`RateLimit(limit, window, key)` allows `limit` requests per `window` for each key. More get 429 Too Many Requests, with a `Retry-After` header:

```go
// At most 10 login attempts per email and IP in 10 minutes
webrouter.Post("/login", loginController.Login).
    AddMiddleware(middleware.RateLimit(10, 10*time.Minute, middleware.ByIPAndFormValue("email")))
```

| Key | Counts per |
|-----|------------|
| `middleware.ByIP` | IP address |
| `middleware.ByUser` | Logged-in user, or IP if nobody is logged in. Add it after `JWTMiddleware` |
| `middleware.ByIPAndFormValue("email")` | IP address and the value of a form field |

Or write your own `func(*request.Requestbase) string`.

- **Behind a proxy**, such as nginx or Cloudflare, every request has the proxy's IP address, so `ByIP` counts all your users as one. Write a key that reads the proxy's header. Only trust the header if nobody can reach the app around the proxy.
- **The counters are in memory.** They start over when the app restarts, and each instance of the app has its own.

Use it on login, on password reset and on everything that sends a mail or costs money.


## Security headers

`app.Start()` sets these headers on every reply:

| Header | Effect |
|--------|--------|
| `X-Content-Type-Options: nosniff` | The browser never guesses a file's type |
| `X-Frame-Options: DENY` | Other sites can't show the app in a frame |
| `Content-Security-Policy: frame-ancestors 'none'; object-src 'none'; base-uri 'self'` | The same for newer browsers, no plugins, and no `<base>` to other sites |
| `Referrer-Policy: strict-origin-when-cross-origin` | Other sites only see your domain, not the full address |
| `Strict-Transport-Security: max-age=31536000` | Only https for a year. Only sent when the app itself answers over https and `APP_ENV` isn't `dev` |

- **The policy doesn't limit scripts.** Write a stricter `Content-Security-Policy` if you can. An action can set its own value, and it replaces Going's.
- **When a proxy handles https**, the app doesn't see it, and `Strict-Transport-Security` isn't sent. Set it in the proxy.


## Request size

A request body can be at most 10 MB. Change it for the whole app with `APP_MAX_BODY_BYTES` in `.env`, or for one route with `MaxBody`:

```go
webrouter.Post("/attachments", new(AttachmentController), "Create").MaxBody(25 << 20) // 25 MB
```

A larger one gets 413 `Request body too large`, and the action doesn't run. Before v0.1.31 it got 400, and a form without files could never be over 10 MB, no matter what `MaxBody` said.

### Time limits

A slow client can't hold a connection open forever:

| What | Limit |
|------|-------|
| Sending the request | 60 seconds, or 15 minutes on a route with `MaxBody` |
| The first part of the answer | 120 seconds from the start of the request, or 2 minutes more than the upload may take on a route with `MaxBody` |
| Each next part of the answer | 120 seconds |

So a large download may take as long as it needs, while the client keeps taking it (from v0.1.30). Before, everything was cut off after two minutes, also the answer to a slow upload.


## Static files

Everything in `internal/resources/assets` can be fetched at `/assets/` by anyone who knows its name, so never put secrets there. A folder is 404, unless it has an `index.html`. Before v0.1.31 it showed a list of its files.


## Secrets in the database and in JSON

- Encrypt sensitive columns with the `Encrypted` cast, see [Database](db.md#encryption).
- Mark secret fields on a model with `hidden:"true"`, so `PrintJson` leaves them out. It only works on models, see [Response](response.md#what-ends-up-in-the-json).
- Use `Where("email", email)` with values from the user. Going sends them as parameters, never as part of the SQL.
