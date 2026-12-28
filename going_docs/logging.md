# Logging

- [Introduction](#introduction)
- [Settings](#settings)
- [Writing to the log](#writing-to-the-log)
- [Slow queries](#slow-queries)
- [Panics](#panics)
- [What Going logs](#what-going-logs)
- [Your own handler](#your-own-handler)


## Introduction

Going logs with Go's standard `log/slog`, and so should your app. There is no logger to create or pass around: `app.NewApp()` reads the settings from `.env`, and everything goes to standard error.

From v0.1.23.


## Settings

```env
# json or text. Empty gives the plain lines of Go's log package
LOG_FORMAT=json
# debug, info, warn or error. Empty is info
LOG_LEVEL=info
# Log queries that take this many milliseconds or longer. Empty is 500, 0 turns it off
DB_SLOW_QUERY_MS=200
```

The same line with each `LOG_FORMAT`:

```
(empty)  2026/12/28 03:00:00 INFO order paid order=7 amount=120
text     time=2026-12-28T03:00:00.000+01:00 level=INFO msg="order paid" order=7 amount=120
json     {"time":"2026-12-28T03:00:00.000+01:00","level":"INFO","msg":"order paid","order":7,"amount":120}
```

- **Use `json` in production** when a log service reads the lines. Each line is then one object, also a panic with its stack trace.
- **Put a comment on a line of its own.** `LOG_FORMAT= # json or text` is read as the format `# json or text`.
- **A value Going doesn't know** is logged as an error when the app starts, and the log keeps its plain format.


## Writing to the log

Write a fixed message, and put what varies in attributes after it, so the lines can be searched:

```go
import "log/slog"

slog.Info("order paid", "order", order.Id, "amount", order.Amount)
slog.Warn("the feed is empty", "url", feed.URL)
slog.Error("could not send the mail", "user", user.Id, "error", err)
```

| Level | Use it for |
|---|---|
| `slog.Debug` | Details you only want while you look for a fault |
| `slog.Info` | Something normal that is worth knowing |
| `slog.Warn` | Something odd that the app handled |
| `slog.Error` | Something that failed and that someone should look at |

- **Never log secrets or personal data**: passwords, tokens, keys, or a whole request or model.
- **`log.Print` still works.** With a `LOG_FORMAT` it becomes a line at the `INFO` level. `LOG_LEVEL` never hides it, since `log.Fatal` writes there why the app stops.


## Slow queries

A query a model runs is logged as a warning when it takes `DB_SLOW_QUERY_MS` or longer:

```
level=WARN msg="slow query" duration_ms=812.4 sql="SELECT … FROM todos WHERE title LIKE ?1"
```

- **The values are never logged**, only their placeholders, since they can be secret.
- **`LOG_LEVEL=debug` logs every query** as `query`, with its time. Use it to find out what a page asks the database.
- **Raw SQL** through `db.Conn(ctx)` and `db.Pool()` isn't timed.


## Panics

Going catches a panic in a request, in a [job](jobs.md#panics) and in a [websocket hub](socket.md#errors-and-panics), and logs it with its stack trace. The app goes on.

It doesn't catch a panic in a goroutine you start yourself. That still stops the whole app. Do the same there:

```go
import (
    "runtime/debug"

    "github.com/nicklasjeppesen/going_internal/super/logging"
)

go func() {
    defer func() {
        if recovered := recover(); recovered != nil {
            logging.Panic("import panicked", recovered, debug.Stack(), "file", name)
        }
    }()
    importFile(name)
}()
```


## What Going logs

| Message | Level | Meaning |
|---|---|---|
| `query failed` | error | The database refused a query. [`Err()`](db.md#errors) returns the same error |
| `query rejected` | error | A column name or an operator isn't one, so the query [didn't run](db.md#column-names-and-operators) |
| `relation not loaded` | error | `With` names a relation the model doesn't have |
| `slow query` | warn | See [Slow queries](#slow-queries) |
| `request panicked` | error | A panic in a request |
| `job panicked` | error | A panic in a [job](jobs.md#panics) |
| `job is still running, skipping this time` | warn | A [job](jobs.md#overlap-prevention) takes longer than the time between its runs |
| `websocket handler failed` | error, warn or info | A [hub's handler](socket.md#errors-and-panics) returned an error, or the event is unknown |


## Your own handler

To send the log somewhere else, leave `LOG_FORMAT` empty and set your own `slog` handler right after `app.NewApp()`:

```go
app := app.NewApp()
slog.SetDefault(slog.New(yourHandler))
```

Going's own lines go through it too.
