# Response

- [Introduction](#introduction)
  - [What an action can return](#what-an-action-can-return)
- [JSON](#json)
  - [What ends up in the JSON](#what-ends-up-in-the-json)
- [Text](#text)
- [Redirects](#redirects)
  - [To a named route](#to-a-named-route)
  - [Back](#back)
- [Validation errors and flash data](#validation-errors-and-flash-data)
  - [Old input](#old-input)
- [Error responses](#error-responses)
- [Writing the response yourself](#writing-the-response-yourself)


## Introduction

An action returns a function that writes the reply. `Response` and `Fail` make these functions. An app keeps one of each in its base controller:

```go
import (
    "net/http"

    "github.com/nicklasjeppesen/going_internal/super/response"
)

var Response = response.NewResponse()
var Fail = response.Fail{}

type Result = func(http.ResponseWriter, *http.Request)
```

```go
func (c *UserController) Show(r Request, id int64) Result {
    user := new(db.User).DB(r.R.Context()).Where("id", id).First()
    if !user.Any() {
        return Fail.StatusNotFound("User not found")
    }
    return Response.PrintJson(user)
}
```

- **Remember `return`.** `Response.PrintJson(user)` on its own line only builds a function that nobody calls. The user gets an empty page with status 200.
- **The shared `Response` is safe.** `With` and `WithErrors` return a new `Response` for that one reply, so requests never see each other's data.

### What an action can return

Use `Result` for almost everything. These work too (from v0.1.30):

| Return type | The reply |
|-------------|-----------|
| `Result`, `http.HandlerFunc`, or what `RedirectRoute` returns | The function writes it |
| `http.Handler` | Its `ServeHTTP` writes it |
| `error` | 500 `Internal Server Error`. The error is [logged](logging.md), and the user doesn't see its text |
| `(Result, error)` | The error if there is one, or else the `Result` |
| Nothing | The action writes it itself, with `r.W` |

```go
func (c *ReportController) Show(r Request, id int64) (Result, error) {
    report, err := reports.Make(r.R.Context(), id)
    if err != nil {
        return nil, err // logged, and the user gets a 500
    }
    return Response.PrintJson(report), nil
}
```

- **`nil` means that the action has written the reply itself.** Without that, the user gets an empty page with status 200.
- **Any other type stops the app when it starts**, for example a `string`. See [Routes](routing.md#checked-when-the-app-starts). Before v0.1.30 the user got an empty page, and the error in `(Result, error)` was ignored.


## JSON

`PrintJson` sends a value as JSON. Add a status code as the second argument; without it the status is 200:

```go
return Response.PrintJson(user)
return Response.PrintJson(user, http.StatusCreated)
return Response.PrintJson(map[string]any{"ok": true})
```

For a page of rows with links to the next one, see `request.Paginated` in [Database](db.md#pagination).

### What ends up in the JSON

- **Models and collections** are converted with their `ToJson()` method. Fields with `hidden:"true"` or `json:"-"` are left out.
- **Your own types** can have a `ToJson()` method too. `PrintJson` calls it and sends what it returns:

  ```go
  func (invoice Invoice) ToJson() map[string]any {
      return map[string]any{"number": invoice.Number, "total": invoice.Total()}
  }
  ```

- **Everything else** goes through Go's `encoding/json`. It only knows `json` tags: **`hidden:"true"` has no effect on a plain struct**. Use `json:"-"` for secrets there.

The `ToJson` conversion only looks at the value itself and at the items of a slice. A model inside a map or a plain struct is not converted, so call `ToJson()` on it, or its hidden fields are sent:

```go
return Response.PrintJson(map[string]any{
    "user":  user.ToJson(),
    "posts": posts.ToJson(),
})
```

Two things to look out for:

- A value that can't be turned into JSON (a channel or a function, for example) gives an empty body with status 200, and no error.
- `PrintJson(nil)` sends `false`, not `null`.


## Text

`Print` writes a value as text, the way `fmt.Println` does:

```go
return Response.Print("Hello world")
```


## Redirects

`Redirect` sends the user to a path or a URL (302 Found):

```go
return Response.Redirect("/users")
```

Never redirect to an address taken straight from the request, such as `?next=`. Anyone could then make a link to your app that ends on their site. Check that it is a path in your own app first.

### To a named route

`RedirectRoute` makes the URL from the route's name, so it still works when the path changes. Give the values in the order they have in the URL, or name them with `Param`:

```go
return Response.RedirectRoute("users.index")
return Response.RedirectRoute("users.show", user.Id)
return Response.RedirectRoute("posts.show").Param("user", 4).Param("id", 17)
```

`Query` and `Fragment` add what comes after the path:

```go
return Response.RedirectRoute("users.show", 7).Query("tab", "posts").Fragment("latest")
// /users/7?tab=posts#latest
```

An unknown name, or a missing or extra value, panics when the redirect runs, and the user gets a 500 instead of a broken link. So does a value that would lead to another address, such as `..` (from v0.1.31), so check a value from the user first. `RedirectTo(link)` does the same as `RedirectRoute` for a `route.Link` you already have.

### Back

`Back` sends the user to the page they came from (303 See Other). It uses the browser's `Referer` header, and goes to `/` if there is none:

```go
return Response.Back()
```


## Validation errors and flash data

Put data in the session for the **next page** with `WithErrors` and `With`. The view shows it once, and then it is gone:

```go
if result := r.Validate(); result.HasError {
    return Response.WithErrors(result.Errors).Back()
}
return Response.With(map[string]string{"success": "The user is saved"}).RedirectRoute("users.index")
```

They work together with `Redirect`, `RedirectRoute`, `RedirectTo` and `Back`. They do nothing for `Print` and `PrintJson`.

`WithErrors` takes one of three types, and **panics** on any other:

| Type | Result |
|------|--------|
| `map[string][]string` | Used as it is. This is what `Validate()` gives you |
| `map[string]string` | One message per field |
| `string` | One message under the name `error` |

An `error` is not one of them: use `err.Error()`, or better, a message written for the user.

In the view, the data is in `.haserrors`, `.errors`, `.hasflash` and `.flash`. See [Views](view.md#haserrors).

### Old input

A redirect also saves the submitted form fields, so the form can be filled in again with `{{ old "email" . }}`. Fields whose name contains `password`, `passwd`, `secret`, `token` or `csrf` are never saved.

All of this is kept in an encrypted cookie, with room for about 2 KB of text. With a long text in the form there isn't room for everything. The errors and the flash data are kept, and the longest fields are left out of the old input (from v0.1.30). Before, everything was lost.

`.hasold` in the view is true when **all** the old input is there. Use it on a page that edits something, so the saved values are shown when some of the old input is missing. Otherwise the field is empty, and the user saves it like that:

```go
{{ $body := .Post.Body }}
{{ if .hasold }}{{ $body = old "body" . }}{{ end }}
<textarea name="body">{{ $body }}</textarea>
```


## Error responses

`Fail` sends an error message as plain text:

| Call | Status |
|------|--------|
| `Fail.StatusBadRequest(message)` | 400 |
| `Fail.StatusUnauthorized(message)` | 401 |
| `Fail.StatusForbidden(message)` | 403 |
| `Fail.StatusNotFound(message)` | 404 |
| `Fail.StatusInternalServerError(message)` | 500 |

```go
if err != nil {
    log.Printf("could not save the user: %v", err)
    return Fail.StatusInternalServerError("Something went wrong")
}
```

Log the error and send a message of your own. `err.Error()` can show the user table names and SQL.

For an error as JSON, use `PrintJson` with a status:

```go
return Response.PrintJson(map[string]string{"error": "User not found"}, http.StatusNotFound)
```


## Writing the response yourself

A `Result` is an ordinary Go function, so you can write your own when you need a file, a header or a stream:

```go
func (c *ReportController) Show(r Request) Result {
    return func(w http.ResponseWriter, request *http.Request) {
        w.Header().Set("Content-Type", "text/csv")
        w.Header().Set("Content-Disposition", `attachment; filename="report.csv"`)
        fmt.Fprintln(w, "name,email")
    }
}
```

A large file or a stream may take as long as it needs, while the client keeps taking it. See [Time limits](security.md#time-limits).
