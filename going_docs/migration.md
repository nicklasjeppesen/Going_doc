# Migration

- [Introduction](#introduction)
- [Create migration](#create-migration)
- [Run migration](#run-migration)
- [Roll back](#roll-back)
- [Status](#status)
- [Transactions](#transactions)
- [Migrations in tests](#migrations-in-tests)
- [Migrations without markers](#migrations-without-markers)


## Introduction

Going provides simple migration support for SQLite and PostgreSQL. Migrations are plain SQL files managed via the CLI tool.


## Create migration

Create a new migration using the CLI:

```
art make:migration post
```

This creates a timestamped SQL migration file in `internal/database/migrations/scripts/`. Write what the migration does under `-- +up`, and how to undo it under `-- +down`:

```sql
-- 20260618192832_post.sql
-- +up
CREATE TABLE IF NOT EXISTS posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    body TEXT,
    user_id INTEGER NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- +down
DROP TABLE IF EXISTS posts;
```

A later change to the table gets its own migration:

```sql
-- 20260702090000_post_slug.sql
-- +up
ALTER TABLE posts ADD COLUMN slug TEXT;

-- +down
ALTER TABLE posts DROP COLUMN slug;
```

- A marker stands alone on its line. An unknown one, such as `-- +dwon`, is an error, and then no migration runs.
- Leave `-- +down` out when the migration can't be undone. It can't be rolled back then.


## Run migration

Run all pending migrations, in filename order:

```
art migrate
```

The tool reads the `DB_CONNECTION` from your `.env` file and applies all pending migration scripts to the database. The ones that run together are a **batch**.

If a migration fails, `art migrate` stops there and exits with an error code. The ones before it stay, and the next `art migrate` goes on from the one that failed.

### Environment variables

Ensure your `.env` file has the correct database configuration:

```
DB_CONNECTION=sqlite
DB_PATH=./database.db

# or for PostgreSQL:
DB_CONNECTION=Postgres
DB_HOST=localhost
DB_PORT=5432 # may be left out
DB_USER=user
DB_PASS=password
DB_DATABASE=myapp
```

See [Connection](db.md#connection) for TLS and the other settings for PostgreSQL.


## Roll back

Undo the last batch, which is everything the last `art migrate` ran:

```
art migrate:rollback
```

Or undo a number of migrations, no matter which batch they are in:

```
art migrate:rollback --step=2
```

The newest is undone first. The next `art migrate` runs them again.

**A rollback deletes data**: when `-- +down` drops a table or a column, what was in it is gone. In production, a new migration that puts things right is often the safer choice.

If one of the migrations has no `-- +down`, or its file is gone, nothing is rolled back.


## Status

See which migrations have run, and in which batch:

```
art migrate:status
```

```
STATUS   BATCH  MIGRATION
Ran      1      20260618192832_post.sql
Pending  -      20260702090000_post_slug.sql
```

`Ran, file missing` means that the migration has run, but its file is no longer in the folder.


## Transactions

Each migration runs in its own transaction, and so does each rollback. One that fails halfway leaves nothing behind.

On PostgreSQL only one can migrate a database at a time (from v0.1.29). When two servers are deployed at once, the second prints `Waiting for another migration to finish`, and goes on when the first is done.

Some statements don't work in a transaction. Put `-- +no-transaction` in the file to run it without one:

```sql
-- +no-transaction
-- +up
CREATE INDEX CONCURRENTLY posts_user ON posts (user_id);

-- +down
DROP INDEX CONCURRENTLY posts_user;
```

- **PostgreSQL**: `CONCURRENTLY` also has to be the only statement in its section.
- **SQLite**: `PRAGMA foreign_keys` does nothing in a transaction, so a migration that uses it without the marker is an error.
- **If it fails halfway**, what it had already done stays. Clean up by hand before you run it again.


## Migrations in tests

Let Going run the migrations in a test database too. Running the files yourself would run `-- +down` right after `-- +up`:

```go
t.Setenv("DB_CONNECTION", "sqlite")
t.Setenv("DB_PATH", "file:"+filepath.Join(t.TempDir(), "test.db"))
driver := drivers.DefaultDBConnection(context.Background()).Driver
if err := driver.Migrate(scripts); err != nil { // the path of the scripts folder
    t.Fatal(err)
}
```

`drivers` is `github.com/nicklasjeppesen/going_internal/super/db/drivers`.


## Migrations without markers

Files without markers still work. The whole file is the up section, it runs without a transaction, and it can't be rolled back. To make one that has already run possible to roll back, add `-- +up` at the top and a `-- +down` section. It doesn't run again.

Migrations that ran before Going had batches show `-` as their batch. Going doesn't know which of them ran together, so when they are the last ones, `art migrate:rollback` asks for `--step`.
