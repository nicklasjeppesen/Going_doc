# CLI Commands

- [Introduction](#introduction)
- [Make commands](#make-commands)
  - [make:controller](#makecontroller)
  - [make:apicontroller](#makeapicontroller)
  - [make:model](#makemodel)
  - [make:hub](#makehub)
  - [make:middleware](#makemiddleware)
  - [make:job](#makejob)
  - [make:cert](#makecert)
  - [make:migration](#makemigration)
- [Migrate](#migrate)
  - [migrate:rollback](#migraterollback)
  - [migrate:status](#migratestatus)
- [Project](#project)
  - [check](#check)
  - [route:list](#routelist)
  - [update](#update)
  - [skills:update](#skillsupdate)
  - [key:encryption](#keyencryption)


## Introduction

Going includes a Cobra-based CLI tool called `art` (similar to Laravel's `artisan`). It generates boilerplate code, runs your migrations, checks your app, shows its routes and keeps Going up to date. Run it from your app's root.

`art --help` lists every command, and `art <command> --help` explains one.


## Make commands

### make:controller

Generate a new controller file:

```
art make:controller UserController
```

Generate a resource controller with CRUD methods (Index, Show, Store, Update, Destroy):

```
art make:controller UserController -r
```


### make:apicontroller

Generate a new API controller:

```
art make:apicontroller PostController
```


### make:model

Generate a new model file:

```
art make:model User
```

Generate a model with a migration:

```
art make:model User -m
```

Generate a model with a controller:

```
art make:model User -c
```

Generate a model with both migration and controller:

```
art make:model User -m -c
```


### make:hub

Generate a new WebSocket hub file at `app/http/hubs/`:

```
art make:hub post
```

This creates a hub with the basic structure:

```go
type PostHub struct {
    socket.BaseHub
}

func (post *PostHub) RegisterRoutes() {
    post.On("sendMessage", post.handleNewMessage)
}

func (post *PostHub) handleNewMessage(parameters []string, client *socket.Client) error {
    return nil
}

func (post *PostHub) CancelConnection(client *socket.Client) {}

func (post *PostHub) AppReceiver(message channels.Socket) {}
```


### make:middleware

Generate a new middleware file:

```
art make:middleware LoggingMiddleware
```


### make:job

Generate a new background job file:

```
art make:job CleanupJob
```

It runs at an interval. See [Jobs](jobs.md#at-fixed-times) to run it at a fixed time, such as every night.


### make:cert

Generate a self-signed TLS certificate:

```
art make:cert localhost
```

This uses Go's `generate_cert.go` to create certificate and key files for local development.


### make:migration

Generate a new timestamped SQL migration file:

```
art make:migration create_users_table
```

This creates a file at `internal/database/migrations/scripts/` with a timestamp prefix. The file is driver-specific (SQLite or PostgreSQL based on your `DB_CONNECTION` env var), and has an `-- +up` and a `-- +down` section. See [Migration](migration.md).


## Migrate

Run all pending database migrations:

```
art migrate
```

This reads the `DB_CONNECTION` from your `.env` file and applies all pending migration scripts. It exits with an error code when one fails.

### migrate:rollback

Undo everything the last `art migrate` ran:

```
art migrate:rollback
```

Undo the last two migrations instead:

```
art migrate:rollback --step=2
```

Only migrations with a `-- +down` section can be undone. See [Roll back](migration.md#roll-back).

### migrate:status

Show which migrations have run:

```
art migrate:status
```

### Supported databases

- **SQLite**
- **PostgreSQL**

### Environment configuration

```
# SQLite
DB_CONNECTION=sqlite
DB_PATH=./database.db

# PostgreSQL
DB_CONNECTION=Postgres
DB_HOST=localhost
DB_PORT=5432 # may be left out
DB_USER=user
DB_PASS=password
DB_DATABASE=myapp
```

See [Connection](db.md#connection) for TLS and the other settings for PostgreSQL.


## Project

These commands came later than the others. Each one says from which version, and `art update` gets them. An app from before v0.1.25 doesn't have `art update` yet. Run this once instead:

```
go get github.com/nicklasjeppesen/going_internal@latest && go mod tidy && go install ./cmd/cli/art
```

### check

Check that every Go file is formatted, and run `go vet` and every test (from v0.1.28):

```
art check
```

```
ok    format: 46 files
ok    go vet: nothing suspicious
ok    tests: 5 packages
```

All three run, also when one fails, and only what is wrong is shown. It changes nothing, and exits with an error code when something is wrong, so a deploy script can stop there.

### route:list

Show every route with its middleware (from v0.1.33):

```
art route:list
```

Show only the routes with a text in their path, name, action or middleware:

```
art route:list login
```

```
Middleware: MiddlewareCors > LoggingMiddleware > CsrfCookieMiddleware > CsrfMiddleware > CsrfContextMiddleware > AuthMiddleware

  METHOD  PATH    NAME         ACTION                         OWN MIDDLEWARE
  GET     /login  login        auth.SessionController.Create  -
  POST    /login  login.store  auth.SessionController.Store   RateLimit(…)

2 routes
```

A request goes through the middleware from left to right: first the shared ones above the table, then the route's own in the last column. Routes with the same shared middleware are shown together. `RateLimit(…)` is a middleware that `RateLimit` made.

The app isn't started, and it needs no database. A mistake in a route is shown instead of the list.

- **It runs `RegisterMaps`** in `internal/app/providers/route`, so your routes must be registered there, as in the template.
- **Routes added to the app's `http.ServeMux` directly aren't shown**, such as `/assets/` and Swagger.
- **It shows which middleware a route has, not what it lets through.** `/login` is open, because `AuthMiddleware` in the template has a list of public routes.

See [Middleware](middleware.md) and [Routing](routing.md).

### update

Update Going to the newest version, or to the one you give (from v0.1.25):

```
art update
art update v0.1.33
```

This changes `go.mod` and `go.sum`, and installs `art` again with the commands of that version. If your app has the general skills (see below), they are updated too (from v0.1.27). If Going can't be updated, `go.mod` and `go.sum` stay as they were.

Your app runs on the new version too, so run `art check` afterwards. What to look for in each version is in the [releases](https://github.com/nicklasjeppesen/going_internal/releases).

### skills:update

Going comes with skills: short guides that tell a coding agent how to build an app with Going. Put those of your app's version in the app (from v0.1.27):

```
art skills:update
```

They are written to `.agents/skills`, with links from `.claude/skills`, and `.agents/going-skills.json` remembers what was written. Commit all three. Your own skills, with other names, are never touched.

If you have changed one of Going's skills, nothing is written, and the command lists the files. Move your changes to a skill of your own, and replace the files with:

```
art skills:update --force
```

### key:encryption

Put a random key in `DB_ENCRYPTION_KEYS` in `.env`, for [encrypted columns](db.md#encryption) (from v0.1.25):

```
art key:encryption
```

It stops if there already is a key, since what is encrypted with it would be lost. Add a new key in front of the old ones instead:

```
art key:encryption --rotate
```

The new key encrypts from now on, and the old ones can still decrypt. See [Keys](db.md#keys) for when an old key can be removed.

The key isn't printed. **Keep a copy somewhere safe: without it the encrypted data is lost.**
