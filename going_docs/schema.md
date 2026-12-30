# Schema Builder

- [Introduction](#introduction)
- [Defining a table](#defining-a-table)
- [Column types](#column-types)
- [Modifiers](#modifiers)
- [Known limits](#known-limits)


## Introduction

**The schema builder is a prototype.** It turns a table definition written in Go into the text of a `CREATE TABLE` statement, and that is all it does. It never connects to the database, `art migrate` doesn't use it, and it can't change or drop a table.

Use [SQL migrations](migration.md) for your tables. The schema builder can write a first draft of one for you.


## Defining a table

Fill in a `Blueprint` and compile it with the grammar for your database:

```go
import "github.com/nicklasjeppesen/going_internal/super/db/schema"

posts := &schema.Blueprint{TableName: "posts"}
posts.String("title")
posts.String("slug").Unique()
posts.LongText("body")
posts.ForeignId("user_id").Constrained().OnDelete_("cascade")
posts.Boolean("is_published").Default(false)
posts.Decimal("reading_time", 5, 2).Nullable()
posts.Timestamps()

fmt.Println(schema.PostgresGrammar{}.Compile(posts))
```

It prints:

```sql
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  body TEXT NOT NULL,
  user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  is_published BOOLEAN NOT NULL DEFAULT false,
  reading_time DECIMAL(5,2),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

Change the two time columns as described in [Known limits](#known-limits), and put the SQL under `-- +up` in a [migration](migration.md).


## Column types

| Method | PostgreSQL | SQLite |
|--------|------------|--------|
| `String(name)` | `VARCHAR(255)` | `TEXT` |
| `Text(name)`, `LongText(name)` | `TEXT` | `TEXT` |
| `Boolean(name)` | `BOOLEAN` | `INTEGER` |
| `DateTime(name)` | `TIMESTAMP` | `TEXT` |
| `Decimal(name, precision, scale)` | `DECIMAL(precision,scale)` | `NUMERIC` |
| `JSON(name)` | `JSONB` | `TEXT` |
| `ForeignId(name)` | `INTEGER` | `INTEGER` |

Two methods add several columns, or one with a fixed name:

- `Timestamps()` adds `created_at` and `updated_at`, both nullable.
- `SoftDeletes()` adds a nullable `deleted_at`. It only adds the column. Map it with `SoftDelete` in the model to use it, see [Soft delete](db.md#soft-delete).


## Modifiers

A column is `NOT NULL` unless you say otherwise. Chain modifiers on it:

| Modifier | Effect |
|----------|--------|
| `Nullable()` | Allows `NULL` |
| `Unique()` | Adds `UNIQUE` |
| `Default(value)` | Adds `DEFAULT value` |
| `Constrained()` | Adds a foreign key to the table named after the column: `user_id` → `users(id)` |
| `OnDelete_(action)` | Adds `ON DELETE …` to a `Constrained()` column. Note the underscore in the name |


## Known limits

Check these before you use the SQL:

- **`Timestamps()` doesn't fit the models.** The columns have no default (and are `TEXT` in SQLite), so a new row has no `created_at` and `updated_at`, and the model's times are empty. Before v0.1.29 `Save()` even panicked after it had stored the row. Change both lines in the SQL:

  ```sql
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
  ```

- **SQLite gets no `id` column.** `PostgresGrammar` always adds `id SERIAL PRIMARY KEY`, but `SQLiteGrammar` doesn't. Add it yourself as the first column:

  ```go
  posts.Columns = append(posts.Columns, &schema.Column{Name: "id", Type: "id"})
  ```

  Do this for SQLite only.
- **Text defaults aren't quoted for PostgreSQL.** `Default("draft")` becomes `DEFAULT draft`, which PostgreSQL rejects. Write the quotes yourself: `Default("'draft'")`. `SQLiteGrammar` adds them for you, so there you leave them out.
- **`Constrained()` only adds an `s`.** `category_id` points to `categorys`. Set the table yourself after it:

  ```go
  category := posts.ForeignId("category_id").Constrained()
  category.References = "categories"
  ```

- **There are no indexes, primary keys of your own, checks or integer columns** other than `ForeignId`. Add them to the SQL by hand.
- **Names go into the SQL as they are.** Never use names that come from a user.
