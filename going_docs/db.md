# ORM - Database access

- [Introduction](#introduction)
- [Setup](#setup)
- [Connection](#connection)
- [Column types and casts](#column-types-and-casts)
- [Encryption](#encryption)
- [Querying](#querying)
- [Errors](#errors)
- [Create](#create)
- [Update](#update)
- [Delete](#delete)
- [Soft delete](#soft-delete)
- [Callbacks](#callbacks)
- [Where conditions](#where-conditions)
- [Eager loading](#eager-loading)
- [Counting](#counting)
- [Transactions](#transactions)
- [Select (raw queries)](#select-raw-queries)
- [Pagination](#pagination)
- [Add routes](#add-routes)


## Introduction

This section introduces how to use the built-in ORM for Going.
The ORM is inspired by Laravel's Eloquent and provides an ActiveRecord pattern with a chainable query builder, supporting PostgreSQL and SQLite.


## Setup

To create a new ORM model, define a struct that embeds `ActiveRecord[*YourType]`. It is strongly recommended to place model files in `/app/models/db/`.

The struct includes the `ActiveRecord` generic type, which should be a pointer to the current struct. Every field represents a column in the database.

The `DB(ctx)` function is required - it initializes the ORM with table name, columns, and a database connection:

```go
import (
    "context"

    . "github.com/nicklasjeppesen/going_internal/super/db"
    . "github.com/nicklasjeppesen/going_internal/super/db/types" // Columns
)

type User struct {
    ActiveRecord[*User] `json:"-" swaggerignore:"true"`
    Name                string `json:"name" validate:"required"`
    Age                 int64  `json:"-" validate:"min=0,max=99"`
    Email               string `json:"email" validate:"required"`
    Password            string `json:"password" validate:"required" hidden:"true"`
    SessionToken        string `json:"-" hidden:"true"`
    Company_id          int64  `json:"Company_id" validate:"required"`
}

// Creating DB instance
func (_user User) DB(ctx context.Context) *User {
    user := &User{}
    user.Table = "users"
    user.Columns = user.columns()

    // Creating ORM with context
    user.ParentDB = CreateORM(ctx, user)
    return user
}

func (user *User) columns() Columns {
    return Columns{
        // Column        "values"
        "age":          &user.Age,
        "name":         &user.Name,
        "email":        &user.Email,
        "password":     &user.Password,
        "sessiontoken": &user.SessionToken,
        "company_id":   &user.Company_id,
    }
}
```

### JSON and struct tags

- `json:"-"` hides the field from JSON output.
- `hidden:"true"` hides the field when the model is serialized to JSON via `ToJson()`.
- `validate:"..."` tags are used by the validation system.


## Connection

The database is chosen in `.env`. SQLite only needs the path to its file:

```env
DB_CONNECTION=sqlite
DB_PATH=./database.db
```

PostgreSQL has more settings. The last three are from v0.1.34, and may be left out like `DB_PORT`:

```env
DB_CONNECTION=Postgres
DB_HOST=db.example.com
DB_PORT=5432
DB_USER=user
DB_PASS=password
DB_DATABASE=myapp
DB_SSLMODE=verify-full
DB_SSLROOTCERT=/etc/ssl/provider-ca.pem
DB_ANSWER_TIMEOUT_MS=30000
```

### TLS to PostgreSQL

`DB_SSLMODE` decides whether the connection is encrypted:

| Value | Encrypted | Checks who answers |
|-------|-----------|--------------------|
| `disable`, or empty | no | no |
| `require` | yes | no |
| `verify-full` | yes | yes, both the certificate and the host name |

**Without `DB_SSLMODE` there is no TLS**, and the password and all data can be read on the way. That is only for a database on the same machine or a private network. Use `verify-full` over any other.

Set `DB_SSLROOTCERT` to your provider's certificate file when the certificate isn't signed by a public authority. Leave it out otherwise.

### Time limit

A query, `BEGIN` or `COMMIT` that PostgreSQL doesn't answer within 30 seconds fails, so a request doesn't wait forever for a database that hangs. Change the limit with `DB_ANSWER_TIMEOUT_MS`, in milliseconds. `0` is no limit.

Give a query that takes longer, such as a report, a limit of its own. Then that one counts instead:

```go
ctx, cancel := context.WithTimeout(ctx, 5*time.Minute)
defer cancel()
orders := Order{}.DB(ctx).Where("year", 2026).Get()
```

Migrations have no limit.

### Number of connections

From v0.1.34 an app has at most 20 connections to PostgreSQL, and further queries wait for their turn. PostgreSQL takes 100 in all unless it is set up for more, so there is room for four instances of the app. Change it in `main.go` when you have more of them, or a bigger database:

```go
db.Pool().SetMaxOpenConns(10)
db.Pool().SetMaxIdleConns(10)
```


## Column types and casts

A field of type `string`, `int64`, `float64`, `bool` or `time.Time` is mapped with just a pointer to it. Any other type needs a **cast**, which converts between the field and the column. Reading a column into another type without a cast panics.

```go
type Status string

const (
    StatusLead   Status = "lead"
    StatusActive Status = "active"
    StatusClosed Status = "closed"
)

type Priority int64

const (
    PriorityLow Priority = iota + 1 // start at 1, so 0 means "not set"
    PriorityNormal
    PriorityHigh
)

type Address struct {
    Street string `json:"street"`
    City   string `json:"city"`
}

type Customer struct {
    ActiveRecord[*Customer] `json:"-" swaggerignore:"true" validate:"-"`
    Name      string     `json:"name" validate:"required"`
    Active    bool       `json:"active"`
    Status    Status     `json:"status"`
    Priority  Priority   `json:"priority"`
    Address   Address    `json:"address"`
    Tags      []string   `json:"tags"`
    ClosedAt  *time.Time `json:"closed_at"`
}

func (customer *Customer) columns() Columns {
    return Columns{
        "name":       &customer.Name,
        "active":     &customer.Active,
        "status":     Enum(&customer.Status, StatusLead, StatusActive, StatusClosed),
        "priority":   Enum(&customer.Priority, PriorityLow, PriorityNormal, PriorityHigh),
        "address":    JSON(&customer.Address),
        "tags":       JSON(&customer.Tags),
        "closed_at":  Nullable(&customer.ClosedAt),
    }
}
```

The cast is only in `Columns`. The rest of the code uses the field's own Go type:

```go
customer := Customer{}.DB(ctx)
customer.Name = "Anna"
customer.Status = StatusLead
customer.Priority = PriorityHigh
customer.Address = Address{Street: "Nygade 1", City: "Aarhus"}
if _, err := customer.Save(); err != nil {
    return err
}

urgent := Customer{}.DB(ctx).Where("priority", ">", PriorityLow).Get()
```

| Cast | Field | Column |
|---|---|---|
| `JSON(&field)` | A struct, slice, map or anything else `encoding/json` handles | `TEXT`, or `JSON`/`JSONB` on PostgreSQL. A nil slice, map or pointer is `NULL` |
| `Nullable(&field)` | A pointer to a `string`, `int`, `int64`, `float64`, `bool`, `time.Time`, or a type based on one of the first five | The same column type, with `NULL` for nil |
| `SoftDelete(&field)` | `*time.Time` | A `TIMESTAMP` that allows `NULL`. `Delete` sets it instead of removing the row, see [Soft delete](#soft-delete) |
| `Encrypted(&field)`, `BlindIndex(&field)` | A `string`, or a type based on it | `TEXT`. See [Encryption](#encryption) |
| `Enum(&field, allowed...)` | A `string`, `int`, `int64`, or a type based on one of them | Text or whole number |

### Enum

- **Only the listed values can be written.** Another value makes `Save` and `Update` return an error, and nothing is written. That includes a field that was never set (`""` or `0`), unless you list it.
- **Any value can be read**, so rows with a value you have since removed from the list still load. `Update` leaves such a value alone until you change the field.
- **Prefer text** unless the order matters. With `iota`, only add new values at the end: inserting one changes what the stored numbers mean.
- `NULL` is read as `""` or `0`.

### NULL without Nullable

A field that isn't a pointer reads `NULL` as its zero value (`""`, `0`, `false`). The column stays `NULL` through an `Update` until you change the field. Use `Nullable` when the code has to tell `NULL` from the zero value, or set a column to `NULL`.

### Times

Every time is stored and read in UTC, no matter which time zone the app or the server runs in. Going converts the times you save and search for, so they agree with `DEFAULT CURRENT_TIMESTAMP`. This goes for PostgreSQL from v0.1.21, and for SQLite from v0.1.29. Convert a time when you show it:

```go
copenhagen, err := time.LoadLocation("Europe/Copenhagen")
if err != nil {
    return err
}
fmt.Println(task.Due.In(copenhagen).Format("02.01.2006 15:04"))
```

- **A `DATE` column gets the date in UTC.** Midnight in Copenhagen is still the day before in UTC, so make the date in UTC. `time.Parse("2006-01-02", …)` already does:

  ```go
  now := time.Now().In(copenhagen)
  task.Day = time.Date(now.Year(), now.Month(), now.Day(), 0, 0, 0, 0, time.UTC)
  ```

- **Raw SQL** through `db.Conn(ctx)` isn't converted: pass `moment.UTC()`.
- **Another time zone** for a PostgreSQL connection can be chosen with `timezone=…` in your own connection string. Then `DEFAULT CURRENT_TIMESTAMP` in a `TIMESTAMP` column no longer agrees with the times Going writes.
- **PostgreSQL before v0.1.21** stored times in `TIMESTAMP` columns in local time, and those rows aren't changed for you. `TIMESTAMPTZ` columns were always right.
- **SQLite before v0.1.29** stored them in local time with the offset in the text, such as `2026-06-18 21:28:32+02:00`. They are still read right, but SQLite compares and sorts them as text, so old and new rows end up in the wrong order. Convert them once, with a backup taken, for each time column and offset:

  ```sql
  UPDATE posts SET updated_at = strftime('%Y-%m-%d %H:%M:%f+00:00', updated_at)
  WHERE updated_at LIKE '%+02:00';
  ```

### Values that can't be read

If a cast can't read a value, such as invalid JSON, the rest of the row is loaded and [`Err`](#errors) names the column. `Update` returns an error until you set that field, so the stored value isn't overwritten by accident.

The same happens when a plain field doesn't fit its column, such as an `int64` for a column with text (from v0.1.29; before, it panicked). The field is empty, and the reason is in the log and in `Err`.

### Your own cast

Implement `Cast` with a pointer to the field:

```go
type Cast interface {
    ToDatabase() (any, error)     // nil for NULL
    FromDatabase(value any) error // value is nil for NULL
}
```

```go
// CommaSeparated stores a list as "a,b,c".
type CommaSeparated struct{ Field *[]string }

func (cast CommaSeparated) ToDatabase() (any, error) {
    return strings.Join(*cast.Field, ","), nil
}

func (cast CommaSeparated) FromDatabase(value any) error {
    switch text := value.(type) {
    case nil:
        *cast.Field = nil
    case string:
        *cast.Field = strings.Split(text, ",")
    default:
        return fmt.Errorf("can't read a %T column into a list", value)
    }
    return nil
}

// in columns():
"tags": CommaSeparated{&customer.Tags},
```

Leave the field unchanged when `FromDatabase` returns an error. `ToDatabase` must give the same value every time for the same field: that is how `Update` sees whether it was changed.


## Encryption

`Encrypted` stores a text field encrypted, with AES-256-GCM. The code works with the plain text, and the database only sees the encrypted value:

```go
type Patient struct {
    ActiveRecord[*Patient] `json:"-" swaggerignore:"true" validate:"-"`
    Name string `json:"name" validate:"required"`
    Cpr  string `json:"-"` // ToJson would show the plain text
    Note string `json:"-"`
}

func (patient *Patient) columns() Columns {
    return Columns{
        "name":      &patient.Name,
        "cpr":       Encrypted(&patient.Cpr),
        "cpr_index": BlindIndex(&patient.Cpr), // only needed to search for it
        "note":      Encrypted(&patient.Note),
    }
}
```

```sql
CREATE TABLE patients (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    cpr TEXT,
    cpr_index TEXT UNIQUE,
    note TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

- **Only text fields** can be encrypted: a `string`, or a type based on it.
- **`ToJson()` shows the plain text**, so hide the field with `json:"-"`.
- **Don't rename the table or the column.** Each value is bound to both, so it can't be moved to another column. After a rename the stored values can't be read.
- **Plain text already in the column isn't encrypted for you**: reading it gives an error. Add a new column for the encrypted value, and copy the old one over in code.
- `NULL` is read as `""`, and stays `NULL` until you change the field.

### Keys

The keys are in `DB_ENCRYPTION_KEYS`. Put a random one in your `.env` with [`art key:encryption`](cli.md#keyencryption) (from v0.1.25):

```bash
art key:encryption
```

To set it somewhere else, such as in the environment on a server, make the key yourself:

```bash
openssl rand -base64 32
```

```env
DB_ENCRYPTION_KEYS=<key>
```

**If you lose the keys, the encrypted data is lost.** Keep a copy, but not together with the database's backups: whoever has both can read everything. Never commit them.

To replace a key, put the new one first and keep the old one after it, separated by a comma. `art key:encryption --rotate` does that in your `.env`:

```env
DB_ENCRYPTION_KEYS=<new key>,<old key>
```

The first key encrypts, and all of them can decrypt and search. Then update every row, and remove the old key when all of them are done. `Update` encrypts a value made with an old key again, also when nothing was changed:

```go
query := Patient{}.DB(ctx) // add .WithDeleted() when the model has soft delete
patients := query.Get()
if err := query.Err(); err != nil {
    return err // keep the old key
}
for _, patient := range patients {
    if err := patient.Update(); err != nil {
        return err
    }
}
```

Go through a large table one page at a time, for example with `After("id", cursor, 500)`.

### Searching

The same text is encrypted to a new value every time, so the database can't compare encrypted values. `BlindIndex` stores a keyed hash (HMAC) of the field next to it, and `WhereEncrypted` searches in that. Give it the name of the encrypted column, not of the index:

```go
patient := Patient{}.DB(ctx).WhereEncrypted("cpr", "010203-1234").First()
if err := patient.Err(); err != nil {
    return err
}
```

- **Only exact matches** are found. Upper and lower case count as different, so trim and lowercase an email the same way before saving and searching. To find a word in a text, see [Searching in a text](#searching-in-a-text).
- **The index shows which rows have the same value** to anyone who can read the database. Don't use it for a field with few possible values, such as a yes or no.
- **An empty text has no index**, so the index column must allow `NULL`, and `WhereEncrypted` with `""` is an error.
- **`UNIQUE` on the index column** keeps values unique. While a key is being replaced, it doesn't catch a duplicate between a row with the old key and one with the new.
- **Adding a `BlindIndex` later**: rows get their index the next time they are saved, and can't be found before that.
- `WhereNull` and `WhereNotNull` work on the encrypted column.

`Where`, `WhereIn`, `Or`, `OrderBy`, `OrderByDesc` and `CountBy` on an encrypted column or its index make the whole query fail, and so does a mistake in `WhereEncrypted`. `Count`, `Exists`, `CountBy` and `Delete` return the error, and `Get` and `First` give it through [`Err`](#errors).

### Searching in a text

`SearchIndex` and `SearchEncrypted` find a word, or a part of one, in an encrypted text such as a message or a note (from v0.1.35). Give the text a `SearchIndex` with a column of its own:

```go
type Message struct {
    ActiveRecord[*Message] `json:"-" swaggerignore:"true" validate:"-"`
    Chat_id int64  `json:"chat_id"`
    Body    string `json:"-"`
}

func (message *Message) columns() Columns {
    return Columns{
        "chat_id":    &message.Chat_id,
        "body":       Encrypted(&message.Body),
        "body_block": SearchIndex(&message.Body, &message.Chat_id), // the text, and its group
    }
}
```

Going keeps a copy of the texts in the table `search_blocks`, with up to 500 rows together in each encrypted block. A search decrypts the blocks in memory and looks in them, which is much faster than decrypting every row: about 0.05 seconds for 50,000 messages. Nothing readable is stored.

The table is made once for the whole app, and each `SearchIndex` needs a column and two indexes:

```sql
CREATE TABLE search_blocks (
    id INTEGER PRIMARY KEY AUTOINCREMENT, -- in PostgreSQL: id BIGSERIAL PRIMARY KEY
    source TEXT NOT NULL,
    group_id BIGINT NOT NULL DEFAULT 0,
    last_id BIGINT NOT NULL,
    row_count INTEGER NOT NULL,
    version BIGINT NOT NULL,
    key_id TEXT NOT NULL,
    body TEXT NOT NULL
);
CREATE INDEX search_blocks_group ON search_blocks (source, group_id, id);

ALTER TABLE messages ADD COLUMN body_block BIGINT;
CREATE INDEX messages_body_block ON messages (body_block) WHERE body_block IS NOT NULL;
CREATE INDEX messages_body_loose ON messages (chat_id, id) WHERE body_block IS NULL;
```

Then search for the newest 50 messages in the chats the user is in:

```go
query := Message{}.DB(ctx)
messages := query.SearchEncrypted("body", "bear book", 50, chatIDs...)
if err := query.Err(); err != nil {
    return err
}
```

Every word must be in the text, but in any order, and it may be a part of a longer word. Upper and lower case are the same. With the text `The bears' book`:

| Search | Found |
|--------|-------|
| `bear` | yes |
| `book bear` | yes |
| `bear house` | no, every word must be there |
| `bearing` | no, it knows no grammar and no typos |

In v0.1.35 the whole search had to be in the text in one piece, so `book bear` found nothing.

- **The groups decide what is searched.** Give the ids of the chats the user may see, and look them up on the server. Without any, nothing is found. The group is an `int64` field with a column of its own, and a row where it is `NULL` is never found.
- **Leave the group out** of both `SearchIndex` and `SearchEncrypted` only when everybody may see every row.
- **The newest rows come first** (the highest id). `Where` and `With` work as usual, but `OrderBy`, `Limit` and `OffSet` are ignored.
- **One column is searched at a time**, so all the words must be in that one.
- **Words are split at spaces only**: `bear, book` looks for `bear,` with the comma.
- **An empty search is an error**, so show the usual list then.
- **Change and delete the rows through the model.** Going then takes the old text out of its block in the same transaction. After raw SQL it stays there, encrypted, until the job below has run.

Add a [job](jobs.md) that puts new and changed rows in blocks:

```go
func PackSearchJob() jobs.Job {
    return jobs.Job{
        Title:          "PackSearch",
        Interval:       5 * time.Minute,
        TerminateAfter: 4 * time.Minute,
        Runner: func(job jobs.Job) {
            if _, err := (Message{}).DB(job.Ctx()).PackSearchIndexes(); err != nil {
                slog.Error("the messages can't be packed for searching", "error", err)
            }
        },
    }
}
```

Rows that aren't in a block yet are decrypted one by one, so a new message is found right away. That also goes for the rows a table already has when you add a `SearchIndex`. The first run takes them all, which is some seconds for 50,000.

- **The blocks are only a copy.** You can empty the table with `DELETE FROM search_blocks`, and the job makes them again.
- **When you replace a key**, the job encrypts the blocks with the new one. The rows you still update yourself, see [Keys](#keys).
- **Whoever can read the database** sees how many rows each group has and how long their texts are, but nothing of what they say.

### When a value can't be read

If the key is missing, or the value was changed or isn't encrypted, the rest of the row is loaded and [`Err`](#errors) names the column. `Update` returns an error instead of overwriting the value, until you set the field yourself.


## Querying

Always call `DB(ctx)` before performing any database operations. The context follows Go's standard `context.Context` pattern.

### Get all records
```go
users := User{}.DB(context.Background()).Get() // returns Collection[*User]
```

### Get first record
```go
user := User{}.DB(context.Background()).Where("id", 1).First() // returns *User
```

### With conditions
```go
users := User{}.DB(context.Background()).Where("age", 30).Get()
```

### WhereIn
```go
users := User{}.DB(context.Background()).WhereIn("id", []any{1, 2, 3}).Get()
```

### WhereNull and WhereNotNull
```go
open := Customer{}.DB(ctx).WhereNull("closed_at").Get()
closed := Customer{}.DB(ctx).WhereNotNull("closed_at").Get()
```

### Ordering
```go
users := User{}.DB(context.Background()).OrderBy("name").Get()
users := User{}.DB(context.Background()).OrderByDesc("created_at").Get()
```

### Limit and Offset
```go
users := User{}.DB(context.Background()).Limit(10).OffSet(20).Get()
```

### Eager loading relationships
```go
user := User{}.DB(context.Background()).With("Company").First()
fmt.Println(user.Company().Item()) // returns the related Company
```

### Counting
```go
n, err := User{}.DB(ctx).Where("age", ">", 30).Count()
found, err := User{}.DB(ctx).Where("email", email).Exists()
users := User{}.DB(ctx).WithCount("Posts").Get() // users[0].RelationCount("Posts")
```
See [Counting](#counting).

### Pessimistic locking (PostgreSQL only)
```go
user := User{}.DB(context.Background()).Where("id", 1).LockForUpdate().First()
```


### Errors

`Get` and `First` don't return an error. A failed query is logged and looks like one without rows, so ask `Err()` when the difference matters. No rows is not an error.

`First` returns the model it was called on, so ask that. `Get` returns a list, so keep the query and ask it:

```go
user := User{}.DB(ctx).Where("id", id).First()
if err := user.Err(); err != nil {
    return err // the query failed
}
if user.IsEmpty() {
    // there is no such user
}

query := User{}.DB(ctx).Where("age", 30)
users := query.Get()
if err := query.Err(); err != nil {
    return err
}
```

`Err()` also covers failing `With` and `WithCount` queries, a `With` that names a relation the model doesn't have, a [column name](#column-names-and-operators) that isn't one, and values a [cast](#column-types-and-casts) couldn't read.


## Create

```go
user := new(User).DB(context.Background())
user.Name = "Nicklas"
user.Age = 30
user.Email = "njep@Going.com"
savedUser, err := user.Save() // returns (*User, error) with auto-generated id, created_at, updated_at
```


## Update

Fetch the record, change the values, and call `Update()`. The ORM writes the columns you changed, and `updated_at`, to the row with its primary key, no matter which conditions it was fetched with:

```go
user := User{}.DB(context.Background()).Where("id", 1).First()
user.Age = 1000
if err := user.Update(); err != nil {
    // Handle error
}
```

- **Only changed columns are written**, so two people can change different columns of the same row without undoing each other's change. When both change the same column, the last one wins. To prevent that on PostgreSQL, fetch the row with `LockForUpdate()` in a [transaction](#transactions).
- **A model that wasn't fetched writes every column.** With only the id and one field set, the others are emptied. Fetch the row first.
- **A row that doesn't exist** gives an error, so an update of a row someone has deleted isn't lost in silence:

  ```go
  if err := user.Update(); errors.Is(err, sql.ErrNoRows) {
      // the row is gone
  }
  ```

- **Before v0.1.23** `Update()` wrote every column and returned no error for a missing row.


## Delete

Delete a record by fetching it first and calling `Delete()`. Only that row is deleted, no matter which conditions it was fetched with:

```go
user := User{}.DB(context.Background()).Where("id", 3).First()
user.Delete()
```

On a query that isn't a fetched model, `Delete()` deletes **every** row the conditions match:

```go
User{}.DB(ctx).Where("age", "<", 18).Delete()
```

`Limit`, `OffSet` and `OrderBy` count here too (from v0.1.23; before, they were ignored). This deletes the 100 oldest:

```go
LogLine{}.DB(ctx).OrderBy("id").Limit(100).Delete()
```

**Without an id and conditions, `Delete()` is an error**, and nothing is deleted (from v0.1.29). Before, it emptied the table, and that was easy to do by accident:

```go
user := User{}.DB(ctx).Where("id", 1).First() // forgot With("Company")
err := user.Company().Item().Delete()         // Item is an empty model: an error
```

To empty a table, give a condition that every row matches:

```go
LogLine{}.DB(ctx).Where("id", ">", 0).Delete()
```

The same goes for `ForceDelete()`.


## Soft delete

With soft delete, `Delete()` keeps the row and writes when it was deleted, and the model's queries leave it out. Use it when a row must be possible to get back (from v0.1.23).

Map a `*time.Time` with `SoftDelete`. That is all a model needs:

```go
type Todo struct {
    ActiveRecord[*Todo] `json:"-" swaggerignore:"true"`
    Title     string     `json:"title"`
    DeletedAt *time.Time `json:"-"`
}

func (todo *Todo) columns() Columns {
    return Columns{
        "title":      &todo.Title,
        "deleted_at": SoftDelete(&todo.DeletedAt),
    }
}
```

The column must allow `NULL`, which means not deleted:

```sql
ALTER TABLE todos ADD COLUMN deleted_at TIMESTAMP NULL;
```

```go
todo.Delete()      // marks the row as deleted
todo.Restore()     // not deleted after all
todo.ForceDelete() // removes the row from the database

Todo{}.DB(ctx).Get()               // without the deleted ones
Todo{}.DB(ctx).WithDeleted().Get() // with them
Todo{}.DB(ctx).OnlyDeleted().Get() // nothing but them
```

On a query, the three write functions work on every row it matches:

```go
Todo{}.DB(ctx).Where("project_id", id).Delete()
Todo{}.DB(ctx).Where("project_id", id).Restore()

// Empty the trash after 30 days, for example in a nightly job
Todo{}.DB(ctx).OnlyDeleted().Where("deleted_at", "<", time.Now().AddDate(0, 0, -30)).ForceDelete()
```

- **Everything that reads through the model** leaves deleted rows out: `Get`, `First`, `Count`, `Exists`, `CountBy`, pagination, and relations to the model with `With` and `WithCount`.
- **A relation can show them**: return `todo.BelongsTo(User{}.DB(todo.GetCtx()).WithDeleted())` from the relation's method, for example to show who wrote something after their account was deleted.
- **What belongs to a deleted row isn't deleted.** The comments of a deleted todo are still there. `ON DELETE CASCADE` only happens with `ForceDelete`.
- **`BeforeDelete` runs** on a fetched model, both for `Delete` and `ForceDelete`. `Restore` runs no [callbacks](#callbacks).
- **`UNIQUE` counts deleted rows.** For a value that may be used again, use a partial index instead:

  ```sql
  CREATE UNIQUE INDEX users_email ON users (email) WHERE deleted_at IS NULL;
  ```

- **Raw SQL** sees every row. Write `deleted_at IS NULL` yourself.
- **`auth.Attempt()`** doesn't know your model, so a soft deleted user can still log in with it. Check that yourself.
- **Changing `Nullable` to `SoftDelete`** on an existing column also hides the rows that already have a time in it.


## Callbacks

A model can have methods that run right before it is written. What they change on the model is written too, and an error stops the write:

```go
var ErrNoTitle = errors.New("an article needs a title")

// Runs before both Save and Update
func (article *Article) BeforeSave(ctx context.Context) error {
    article.Title = strings.TrimSpace(article.Title)
    if article.Title == "" {
        return ErrNoTitle
    }
    return nil
}

// Runs before Save only
func (article *Article) BeforeCreate(ctx context.Context) error {
    article.Slug = strings.ReplaceAll(strings.ToLower(article.Title), " ", "-")
    return nil
}
```

| Call | Callbacks, in order |
|---|---|
| `Save()` | `BeforeSave`, `BeforeCreate` |
| `Update()` | `BeforeSave`, `BeforeUpdate` |
| `Delete()` and `ForceDelete()` on a fetched model | `BeforeDelete` |

`Save`, `Update` and `Delete` return the callback's error, and `errors.Is` finds it:

```go
if _, err := article.Save(); errors.Is(err, ErrNoTitle) {
    // show it by the field
}
```

`ctx` is the one the model was made with. Use it for queries in the callback, so they run in the same `db.Transaction` (see [Transactions](#transactions)). From v0.1.29 it also carries a transaction set with `WithTx`, or the one from the deprecated `Transaction` on a model:

```go
func (company *Company) BeforeDelete(ctx context.Context) error {
    hasUsers, err := User{}.DB(ctx).Where("company_id", company.Id).Exists()
    if err != nil {
        return err
    }
    if hasUsers {
        return errors.New("the company still has users")
    }
    return nil
}
```

- **Put them on the row**, the struct that embeds `ActiveRecord`. On a rich model that embeds the row they never run.
- **Use a pointer receiver** (`*Article`). With `Article` the callback changes a copy, and the changes are lost.
- **The signature must match**: a method with one of the four names that isn't a `func(context.Context) error` makes the write fail, instead of never running.
- **`Delete()` on a query runs none**, since the rows are never fetched. Neither do raw SQL and the pivot rows of a `BelongsToMany`. Saving through a `HasMany` relation does run them.
- **A callback can't write its own model**: `article.Update()` in `BeforeSave` returns an error. Just change the fields.
- **A callback that writes other rows needs a transaction** around the whole write. Without one, those rows stay when the write itself fails.
- **There are no After callbacks.** For what should happen because of the change, such as sending a mail, [record an event](events.md#recording-events-on-the-model) or use [`db.AfterCommit`](#transactions).


## Where conditions

The ORM supports several query conditions:

```go
// Basic where
.Where("column", value)

// WhereIn (for IN clauses)
.WhereIn("column", []any{1, 2, 3})

// Encrypted column with a BlindIndex
.WhereEncrypted("column", "value")

// NULL or not NULL
.WhereNull("column")
.WhereNotNull("column")

// An alternative to the condition right before it
.Or("column", value)

// Conditions in parentheses
.WhereGroup(func(query *User) { … })
.OrGroup(func(query *User) { … })

// Polymorphic where
.WhereMorph("entryable", "User")
```

- `WhereIn` takes a `[]any`, so a `[]int64` has to be copied into one first.
- `Where("column", nil)` never matches anything, since nothing equals `NULL` in SQL. Use `WhereNull`.
- `HasMany`, `HasOne` and `BelongsToMany` relations have `WhereNull` and `WhereNotNull` too, next to `Where` and `WhereIn`. See [Relationships](relationships.md).

### Or

`Or` is an alternative to the condition right before it, and to nothing else:

```go
// workspace_id = 1 AND (status = 'open' OR status = 'late')
Todo{}.DB(ctx).Where("workspace_id", 1).Where("status", "open").Or("status", "late")
```

So `Or` never lets rows through that an earlier `Where` keeps out.

**Before v0.1.23** it was an alternative to everything before it, and the query above also found late todos in other workspaces. Look through your uses of `.Or(` when you upgrade.

### Groups

`WhereGroup` puts its conditions in parentheses, so they count as one. Inside it you write a query as usual:

```go
// workspace_id = 1 AND ((status = 'open' AND priority > 3) OR status = 'late')
Todo{}.DB(ctx).Where("workspace_id", 1).WhereGroup(func(query *Todo) {
    query.WhereGroup(func(query *Todo) {
        query.Where("status", "open").Where("priority", ">", 3)
    }).Or("status", "late")
})
```

`OrGroup` is a group as an alternative to the condition right before it. This is the same query:

```go
Todo{}.DB(ctx).Where("workspace_id", 1).Where("status", "late").OrGroup(func(query *Todo) {
    query.Where("status", "open").Where("priority", ">", 3)
})
```

A group without conditions adds nothing.

### Column names and operators

Values are always sent apart from the SQL. Column names and operators can't be, so they are checked (from v0.1.23):

- **A column** is a name, such as `title`, `todos.title` or `"order"` in quotes.
- **An operator** is one the database has, such as `=`, `!=`, `<`, `>=`, `LIKE`, `ILIKE` or `IS NOT`.

Anything else fails the query. It isn't sent, and [`Err()`](#errors) or the returned error says why:

```go
User{}.DB(ctx).OrderBy("name DESC") // fails: write OrderByDesc("name")
User{}.DB(ctx).OrderBy("RANDOM()")  // fails: write raw SQL
```

Still choose from a list of your own when the visitor picks the column to sort by. The check stops SQL, but not sorting by a column nobody should know about.


## Eager loading

Eager loading prevents N+1 query problems by loading related models in advance:

```go
// Load a single relation
company := Company{}.DB(ctx).With("Users").First()
for _, user := range company.Users().Items() {
    fmt.Println(user.Name)
}

// Load multiple relations
user := User{}.DB(ctx).With("Company", "Posts").First()
```

See the [Relationships](relationships.md) section for details on defining relationships.


## Counting

`Count` and `Exists` end a query like `Get` and `First`, but ask the database instead of loading rows. They use the query's `Where`, `WhereIn` and `Or`. `OrderBy`, `Limit` and `OffSet` are ignored, so `Where(…).Limit(1).Count()` still counts every match. Like every other query, they run in the transaction `ctx` carries (see [Transactions](#transactions)), and a SQL error is returned instead of logged:

```go
open, err := Todo{}.DB(ctx).Where("completed_at", "").Count()          // SELECT COUNT(*) … → int64
taken, err := User{}.DB(ctx).Where("email", email).Exists()           // SELECT EXISTS (SELECT 1 … LIMIT 1) → bool
perList, err := Todo{}.DB(ctx).WhereIn("todolist_id", ids).CountBy("todolist_id") // map[any]int64
```

`CountBy(column)` counts the matching rows per value of `column` (`GROUP BY column`). A value with no rows is missing from the map. The keys come from the driver, which gives `int64` for integer columns, so use `perList[int64(id)]`.

`WhereIn` with an empty list matches nothing: `Count` returns 0 and `Get` returns no rows.

### Counting relations

`WithCount` counts the named relations of every row `Get` or `First` returns, the way `With` loads them. `RelationCount` reads a count:

```go
todos := Todo{}.DB(ctx).WithCount("Comments", "Assignees").Get()
for _, t := range todos {
    fmt.Println(t.Title, t.RelationCount("Comments"), t.RelationCount("Assignees"))
}
```

- The names are relation method names, as with `With`.
- **One grouped query per relation for all rows**: `SELECT todo_id, COUNT(*) … WHERE todo_id IN (…) GROUP BY todo_id`. A `BelongsToMany` takes two queries, one for the pivot rows and one for which related rows exist and match. N rows never mean N queries.
- **The relation's own modifiers are respected**: a relation method with `.Where("published", 1)` counts only published rows, and `WherePivot` filters a `BelongsToMany` on the pivot table. A pivot row whose related row is gone isn't counted, so the count always matches `len(relation.Items())` after `With`.
- **A row with no related rows counts 0**, and so does a name `WithCount` wasn't asked for.
- `HasMany`, `HasManyMorph` and `BelongsToMany` can be counted. `WithCount` with a name that isn't a relation method, or with a relation that can't be counted (`BelongsTo`, `HasOne`, `BelongsToMorph`), panics. If a count query fails, the error is logged, the counts stay 0 and [`Err`](#errors) returns it, the same as a failing `Get`.


## Transactions

`db.Transaction` runs a function in a transaction on the default connection (`DB_CONNECTION`). It commits when the function returns nil. It rolls back when the function returns an error (which `Transaction` returns) or panics (the panic goes on after the rollback):

```go
import "github.com/nicklasjeppesen/going_internal/super/db"

err := db.Transaction(ctx, func(ctx context.Context) error {
    user := User{}.DB(ctx).Where("id", id).First()
    user.Name = "Updated Name"
    if err := user.Update(); err != nil {
        return err // rolls back
    }

    entry := Entry{}.DB(ctx)
    entry.Name = "renamed"
    _, err := entry.Save()
    return err
})
```

The transaction travels in the `ctx` the function gets, so you don't pass it around:

- **Models made with `DB(ctx)`** inside the function run their queries in the transaction, and so do the relations they load. Make the models you write inside the function. A model made before the transaction began keeps the context it was made with.
- **Raw SQL** follows it through `db.Conn(ctx)`: the transaction when `ctx` has one, otherwise the shared pool. Write `?` placeholders and wrap the query in `db.Rebind`, which turns them into `$1, $2, …` on Postgres:

  ```go
  _, err := db.Conn(ctx).ExecContext(ctx, db.Rebind("UPDATE users SET age = ? WHERE id = ?"), 40, id)
  ```

- **A nested `db.Transaction(ctx, …)`** runs in the outer transaction. It begins nothing and commits nothing, and only the outermost one commits or rolls back.
- **What must wait for the commit** goes in `db.AfterCommit(ctx, f)`: `f` runs once the outermost transaction has committed, never after a rollback (and right away when `ctx` has no transaction). Deleting a file from disk or sending a notification are typical. `f` gets no context, so capture one from `db.WithoutTx(ctx)`:

  ```go
  err := db.Transaction(ctx, func(ctx context.Context) error {
      if err := upload.DB(ctx).Delete(); err != nil {
          return err
      }
      db.AfterCommit(ctx, func() { os.Remove(upload.Path) })
      return nil
  })
  ```

Helpers:

| Function | What it does |
|---|---|
| `db.Transaction(ctx, fn)` | Run `fn(ctx)` in a transaction, or in the one `ctx` already has |
| `db.TxFrom(ctx) *sql.Tx` | The transaction in `ctx`, or nil |
| `db.Conn(ctx) DBTX` | The transaction in `ctx`, or the shared pool, for raw SQL |
| `db.Pool() *sql.DB` | The default connection's shared pool, the one the ORM uses. Never `Close` it |
| `db.Rebind(query)` | `?` placeholders in the default driver's style |
| `db.AfterCommit(ctx, f)` | Run `f` once the transaction has committed (right away without one, never after a rollback) |
| `db.WithoutTx(ctx)` | `ctx` without its transaction, for a goroutine that outlives it |

**Use `db.Pool()` for your own raw SQL instead of opening a second `*sql.DB` on the same database.** SQLite allows one writer at a time, and with two pools their writers wait for each other. For the same reason, inside a transaction always write through `ctx` (models made with it, or `db.Conn(ctx)`). On SQLite a write through the pool waits for the transaction's lock until it times out.

### Deprecated: `Transaction` on a model

`user.Transaction(func(tx *sql.Tx) error { … })` still compiles, but it is deprecated: use `db.Transaction(ctx, fn)`. It is now a thin wrapper around `db.Transaction` with the model's context, on the model's database. It sets the tx on that model while the callback runs, hands the callback the `*sql.Tx`, and inside an existing `db.Transaction` it joins that one. Other models in the callback need `WithTx(tx)`, which is why `db.Transaction` and models made with `DB(ctx)` are simpler.

`WithTx(tx)` and `SetDbConn(conn)` stay as low-level tools: they set a connection on one model, and it wins over the transaction in `ctx`.

From v0.1.29 the rows that `WithTx(tx).Get()` finds, and their relations, are in the transaction too. So they can't be written after it has ended: fetch them again. `db.AfterCommit` only waits for a transaction made with `db.Transaction`.


## Select (raw queries)

For custom SQL queries, use `Select()` which returns `[]map[string]any`:

```go
results, err := User{}.DB(ctx).Select("SELECT name, age FROM users WHERE age > ?", 25)
if err != nil {
    return err
}
for _, row := range results {
    fmt.Println(row["name"], row["age"])
}
```

Always send values as parameters, never as part of the SQL (from v0.1.29; before, `Select` only took the SQL). Write `?` on both databases: on PostgreSQL Going turns them into `$1, $2, …`.


## Pagination

`Paginate(page, perPage)` fetches one page. The ORM only knows numbers: `r.PageNumber()` reads `?page=` from the request (1 when it is missing or invalid), and `r.Paginated(page)` makes a JSON response with links. Always set an order first:

```go
func (c *SampleController) Get(r request.Requestbase) func(http.ResponseWriter, *http.Request) {
    users := db.User{}.DB(r.R.Context()).OrderBy("id").Paginate(r.PageNumber(), 3)
    return response.NewResponse().PrintJson(r.Paginated(users))
}
```

Example response:

```json
{
    "current_page": 1,
    "data": [
        {
            "created_at": "2026-06-18T19:28:32Z",
            "email": "nicklas@live.dk",
            "id": 1,
            "name": "Nicklas",
            "pivots": null,
            "routes": null,
            "updated_at": "2026-06-18T19:28:32Z"
        }
    ],
    "first_page_url": "/sample?page=1",
    "has_next": true,
    "next_page_url": "/sample?page=2",
    "path": "/sample",
    "per_page": 3,
    "prev_page_url": ""
}
```

The result is a `Page` with `Items`, `Page`, `PerPage` and `HasNext`. A page number or a size under 1 counts as 1. `NextPage()` and `PrevPage()` give the page numbers, or 0 when there is none, and `r.PageURL(number)` turns one into a link that keeps the other query parameters.


## Add routes

The ORM integrates with the routing system to include HATEOAS-style action links in your API responses (Level 3 in the [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html#level3)).

Define your named routes:

```go
func Samplerouter() *customrouter.MyRouter {
    sampleRouter := customrouter.NewMyRouter()
    var sampleController = SampleController{}

    sampleRouter.Get("/sample/index", sampleController.ShowUser).Name("sample.index")
    sampleRouter.Post("/sample/store", sampleController.Store).Name("sample.store")
    sampleRouter.Get("/sample/show/{id}", sampleController.ShowUser).Name("sample.ShowInput")
    return sampleRouter
}
```

Then in your controller, use `AddRoutes()` with the route prefix:

```go
type SampleController struct {
    customrouter.BaseController
}

func (c *SampleController) Get(r request.Requestbase) func(http.ResponseWriter, *http.Request) {
    users := models.User{}.DB(r.R.Context()).AddRoutes("sample").Get()
    return response.NewResponse().PrintJson(users)
}
```

`AddRoutes("sample")` finds all routes with names starting with "sample" and replaces `{id}` placeholders with each model's primary key.

### Foreign key placeholders

If your URL contains a foreign key that is not part of the model, pass a `map[string]string` to `AddRoutes`:

```go
func Samplerouter() *customrouter.MyRouter {
    sampleRouter := customrouter.NewMyRouter()
    var sampleController = SampleController{}

    sampleRouter.Get("/sample/index", sampleController.ShowUser).Name("sample.index")
    sampleRouter.Get("/sample/group/{groupId}/show/{id}", sampleController.ShowUser).Name("sample.ShowInput")
    return sampleRouter
}
```

```go
func (c *SampleController) Get(r request.Requestbase) func(http.ResponseWriter, *http.Request) {
    users := models.User{}.DB(r.R.Context()).AddRoutes(
        "sample",
        map[string]string{"groupId": "1"},
    ).Get()
    return response.NewResponse().PrintJson(users)
}
```

This will return routes with `groupId` replaced by "1" for all objects.
