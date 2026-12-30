# ORM - Database Relationships

- [Introduction](#introduction)
- [BelongsTo](#belongsto)
- [HasOne](#hasone)
- [HasMany](#hasmany)
- [BelongsToMany](#belongs-to-many)
- [BelongsToMorph](#belongstomorph)
- [HasManyMorph](#hasmanymorph)
- [Saving related records](#saving-related-records)
- [Query modifiers](#query-modifiers)
- [Relations built on other relations](#relations-built-on-other-relations)
- [Counting related records](#counting-related-records)


## Introduction

Going ActiveRecord provides a set of relationship types for creating associations between your models. The relationship methods are defined on your model structs.

What a relation loads is kept on the model under the **name of its method**. Going finds the name itself, so `With("Company")` loads what `user.Company().Item()` returns. A relation that isn't loaded is empty: `Items()` gives an empty list and `Item()` an empty model, so check `IsEmpty()`.


## BelongsTo

A belongs-to association sets up a relationship where each instance of the declaring model "belongs to" one instance of the other model. For example, if each user belongs to one company:

```go
type User struct {
    ActiveRecord[*User] `json:"-" swaggerignore:"true" validate:"-"`
    Name                string `json:"name" validate:"required"`
    Age                 int64  `json:"age" validate:"min=0,max=99"`
    Email               string `json:"email" validate:"required"`
    Password            string `json:"password" validate:"required" hidden:"true"`
    SessionToken        string `json:"-" hidden:"true"`
    Company_id          int64  // foreign key
}

func (user *User) columns() Columns {
    return Columns{
        "age":          &user.Age,
        "name":         &user.Name,
        "email":        &user.Email,
        "password":     &user.Password,
        "sessiontoken": &user.SessionToken,
        "company_id":   &user.Company_id,
    }
}

// Set up the relationship
func (user *User) Company() BelongsTo[*Company] {
    return user.BelongsTo(new(Company).DB(user.GetCtx()))
}
```

### Usage

```go
user := new(db.User).DB(context.Background()).With("Company").First()
fmt.Println(user.Company().Item()) // returns Company struct
```

### Convention

Going calls `GetName()` on the related model and appends `_id` to find the foreign key column. For `Company()`, it looks for `Company_id` in the User struct.

### Change what it belongs to

`Attach` sets the foreign key on the model, and `Update()` or `Save()` writes it (from v0.1.29):

```go
if err := user.Company().Attach(company); err != nil {
    return err // the company has no id, for example
}
err := user.Update()
```


## HasOne

A has-one association indicates that one other model has a reference to this model. For example, if each company has one user:

```go
type Company struct {
    ActiveRecord[*Company] `json:"-" swaggerignore:"true" validate:"-"`
    Name                   string `json:"name" validate:"required"`
}

func (c *Company) User() HasOne[*User] {
    return c.HasOne(new(User).DB(c.GetCtx()))
}
```

### Usage

```go
company := new(db.Company).DB(context.Background()).With("User").First()
fmt.Println(company.User().Item()) // returns User struct
```

### Helper function

Define a helper to avoid string conflicts with the `With()` method:

```go
func (c *Company) WithUser() *Company {
    return c.With("User")
}

// Usage
company := new(db.Company).DB(context.Background()).WithUser().First()
fmt.Println(company.User().Item())
```

### Convention

Going calls `GetName()` on the parent model and appends `_id` to look up the foreign key in the related table. For `User()` on Company, it looks for `Company_id` in the users table.


## HasMany

Has-many is similar to has-one, but assumes zero or more related records. Reuse the User struct from the belongs-to example and change the Company struct:

```go
type Company struct {
    ActiveRecord[*Company] `json:"-" swaggerignore:"true" validate:"-"`
    Name                   string `json:"name" validate:"required"`
}

func (c *Company) Users() HasMany[*User] {
    return c.HasMany(new(User).DB(c.GetCtx()))
}
```

### Usage

```go
company := new(db.Company).DB(context.Background()).WithUsers().First()
for _, user := range company.Users().Items() {
    fmt.Println(user.ToJson())
}
```

You can also define a helper:

```go
func (c *Company) WithUsers() *Company {
    return c.With("Users")
}
```


## Belongs to many
association creates a direct many-to-many relationship with another model, with no intervening model. This association indicates that each instance of the declaring model refers to zero or more instances of another model.

```go
func (c *Company) Users() BelongsToMany[*User] {
    return c.BelongsToMany(new(User).DB(c.GetCtx()))
}

func (c *Company) WithUsers() *Company {
    return c.With("Users")
}
```

### Usage

```go
company := new(db.Company).DB(context.Background()).WithUsers().First()
for _, user := range company.Users().Items() {
    fmt.Println(user.Name)
}
```

### Pivot table convention

The pivot table is named alphabetically by combining both model names: `company_user`, with columns `company_id` and `user_id`. Choose another table with `.PivotTable("memberships")` on the relation. The pivot table needs no `id` column of its own. Only the two keys and the `Pivots` columns are read.

### Pivot columns

Include extra columns from the pivot table:

```go
func (c *Company) Users() BelongsToMany[*User] {
    return NewBelongsToMany(new(User).DB(c.GetCtx()), c).PivotCols("active")
}
```

Access pivot data:

```go
company := new(db.Company).DB(context.Background()).WithUsers().First()
for _, user := range company.Users().Items() {
    fmt.Println(user.Name)
    fmt.Println(user.Pivots["active"]) // pivot column value
}
```

When several companies have the same user, each company has its own copy of the user with its own `Pivots`. Before v0.1.29 they shared one, and all showed the values of the last company.

### Pivot operations

```go
// Attach one or more records to the pivot
relation.Attach(userId)
relation.Attach(3, 7)

// The same, with values for the pivot's own columns (from v0.1.29)
relation.Attach(map[any]PivotData{3: {"active": true}, 7: {"active": false}})

// Detach records from the pivot (one or several ids; none = all of the parent's rows)
relation.Detach(userId)
relation.Detach(3, 7)
relation.Detach()

// Update existing pivot records: the related id, and the columns to change.
// An id that isn't attached gives sql.ErrNoRows
relation.UpdateExistingPivot(map[any]map[string]any{userId: {"active": false}})

// Filter by pivot columns
relation.WherePivot("active", true)

// Order by pivot columns
relation.OrderByPivot("created_at")
relation.OrderByPivotDesc("created_at")
```

- `PivotData` is in `github.com/nicklasjeppesen/going_internal/super/db/relationship`.
- **`Attach` returns an error** about every row that wasn't attached. The others are attached, so use a [transaction](db.md#transactions) when it should be all or nothing.
- **`OrderByPivot`** decides over the relation's `OrderBy`. Before v0.1.29 it did nothing.


## BelongsToMorph

Polymorphic associations (inspired by Rails delegates) allow a model to belong to different types. Instead of single table inheritance (STI), you use a type column and an ID column to reference different models.

### The idea

An `Entry` table has `entryable_type` (the model name) and `entryable_id` (the foreign key). This lets you retrieve entries from different models (User, Company, etc.) ordered by creation time.

### Implementation

Define an interface for all delegatable models:

```go
type IEntry interface {
    types.IRepository // Required

    // Abstract methods that each model must implement
    Title() string

    // Optional - can be overridden
    PrintHi() string
}

// Base struct that models embed to become delegatable
type EntryAble struct{}

func (e *EntryAble) PrintHi() string {
    return "Hi from EntryAble"
}
```

Define the Entry model:

```go
type Entry struct {
    ActiveRecord[*Entry]
    Name               string
    EntryAble_type     string
    EntryAble_id       int64
    EntryAble          IEntry // value holder
}

const delegate = "entryable"

// Register all models that can be entryable
var entryAbles = []IEntry{
    new(Company).DB(context.Background()),
    new(User).DB(context.Background()).With("Company"),
}

func (e Entry) DB(ctx context.Context) *Entry {
    entry := &Entry{}
    entry.Table = "entries"
    entry.Columns = Columns{
        "name":             &entry.Name,
        delegate + "_id":   &entry.EntryAble_id,
        delegate + "_type": &entry.EntryAble_type,
    }
    entry.ParentDB = CreateORM(ctx, entry)
    return entry
}

// Set up the relationship
func (e *Entry) Entryable() BelongsToMorphRelation[IEntry] {
    return e.BelongsToMorph(entryAbles, delegate)
}

// Scopes for filtering by type
func (e *Entry) Company() types.IDB[*Entry] {
    return e.WhereMorph(delegate, new(Company).DB(e.GetCtx()).GetName())
}

func (e *Entry) User() types.IDB[*Entry] {
    return e.WhereMorph(delegate, new(User).DB(e.GetCtx()).GetName())
}
```

Models implement the interface:

```go
type Company struct {
    ActiveRecord[*Company]
    Name    string
    EntryAble // embed to become delegatable
}

func (c Company) DB(ctx context.Context) *Company {
    company := &Company{}
    company.Table = "companies"
    company.Columns = Columns{
        "name": &company.Name,
    }
    company.ParentDB = CreateORM(ctx, company)
    return company
}

// Implement the abstract method
func (company *Company) Title() string {
    return company.Name + ", Company Title is called"
}

// Override the default method
func (company *Company) PrintHi() string {
    return company.EntryAble.PrintHi() + " with added logic from Company"
}
```

### Usage

```go
entries := models.Entry{}.DB(context.Background()).With("Entryable").OrderByDesc("id").Company().Get()
for _, entry := range entries {
    fmt.Println(entry.Entryable().Item().Title()) // optional cast it to company struct
    fmt.Println(entry.Entryable().Item().PrintHi())
}
```

- **`Item()` is nil** when the type column is empty, or names a model that isn't in the list.
- **`Attach` sets both columns**, and `Update()` or `Save()` writes them (from v0.1.29): `entry.Entryable().Attach(company)`.

### DB Schema (SQLite)

```sql
CREATE TABLE IF NOT EXISTS entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    entryable_type TEXT NOT NULL,
    entryable_id INTEGER NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TRIGGER IF NOT EXISTS update_entries_updated_at
AFTER UPDATE ON entries
FOR EACH ROW
BEGIN
    UPDATE entries
    SET updated_at = CURRENT_TIMESTAMP
    WHERE id = OLD.id;
END;
```


## HasManyMorph

The inverse of BelongsToMorph - a model has many polymorphic entries:

```go
func (u *User) Entries() HasManyMorph[*Entry] {
	return u.HasManyMorph(Entry{}.DB(u.GetCtx()))
}
```

### Usage

```go
user := new(db.User).DB(context.Background()).With("Entries").First()
for _, entry := range user.Entries().Items() {
    fmt.Println(entry.Name)
}
```


## Saving related records

`HasMany`, `HasOne` and `HasManyMorph` can save a new child for a parent. The relation sets the child's foreign key from the parent, so you only fill in the child's own fields:

```go
company := new(db.Company).DB(ctx).Where("id", 2).First()

user := new(db.User).DB(ctx)
user.Name = "Nicklas"

company.Users().Save(user)   // HasMany: users.company_id = 2
company.Users().Attach(user) // the same as Save
company.User().Save(user)    // HasOne: users.company_id = 2
```

For `HasManyMorph`, both `<name>able_id` and `<name>able_type` are set, the same columns `With()` reads:

```go
user := new(db.User).DB(ctx).Where("id", 2).First()

entry := new(db.Entry).DB(ctx)
entry.Name = "First entry"
user.Entries().Save(entry) // entryable_id = 2, entryable_type = "user"
```

Things to know:

- The parent must be saved (have an id). Otherwise `Save`/`Attach` returns an error and nothing is written.
- The value comes from the parent's local key, `id` by default. With `LocalKey("uuid")` it is the parent's `uuid`; `ForeignKey("owner_id")` picks the child's column (`HasMany`/`HasOne`).
- Each call inserts a new row (it calls the child's `Save()`). To change an existing child, set its foreign key and call `Update()` on it.
- `HasManyMorph.Attach` calls the child's `DB(ctx)` again before saving. The child keeps its own fields only when its `DB()` copies the receiver, as in [Mixins / Concerns](concerns.md) (`entry := &_entry`). With `entry := &Entry{}` the fields are lost, so use `Save` there.
- Up to v0.1.12, `HasMany.Attach` panicked (`interface {} is nil, not int64`), and `HasOne.Save` and `HasManyMorph.Save` did not set the foreign key. Use `HasMany.Save` (or `HasManyMorph.Attach`) on those versions.


## Query modifiers

HasMany and BelongsToMany relationships support query modifiers for filtering, sorting, and limiting the related records:

```go
// Add where conditions to a relationship query
func (c *Company) ActiveUsers() HasMany[*User] {
    return NewHasMany(new(User).DB(c.GetCtx()), c).
        Where("active", true).
        OrderBy("name")
}
```

Modifiers are applied when the relationship is loaded via eager loading (`With()`).

Modifiers are also respected when the relationship is counted (`WithCount()`).

Related rows that are [soft deleted](db.md#soft-delete) are left out, both when they are loaded and when they are counted.


## Relations built on other relations

A relation can be built on another one of the same model, so the keys are only written once (from v0.1.29):

```go
func (c *Company) Users() HasMany[*User] {
    return c.HasMany(new(User).DB(c.GetCtx()))
}

func (c *Company) ActiveUsers() HasMany[*User] {
    return c.Users().Where("active", true)
}
```

`With("Users", "ActiveUsers")` loads both, and each keeps its own rows. Before v0.1.29 both were kept under the name `Users`, and `ActiveUsers()` could show every user.

A method that takes an argument, such as `UsersNamed(name string)`, isn't a relation of its own. `With` can't load it, and it shows the rows of the relation it is built on. Write a query for that instead: `User{}.DB(ctx).Where("company_id", company.Id).Where("name", name).Get()`.


## Counting related records

`WithCount` counts a relation for every row a query returns, with one grouped query per relation instead of one per row. `RelationCount` reads the count:

```go
companies := Company{}.DB(ctx).WithCount("Users", "ActiveUsers").Get()
companies[0].RelationCount("ActiveUsers") // only the users the relation's Where lets through
```

| Relation | Counted with |
|---|---|
| `HasMany` | `SELECT <fk>, COUNT(*) FROM <related> WHERE <fk> IN (…) <relation's Where> GROUP BY <fk>` |
| `HasManyMorph` | the same, with `<morph>_type` = the parent's name |
| `BelongsToMany` | the pivot rows (with `WherePivot`), then which related rows exist and match the relation's `Where` |

A row with nothing related counts 0. `BelongsTo`, `HasOne` and `BelongsToMorph` can't be counted, and `WithCount` panics for them. Count one row's children with the plain query instead, for example `Post{}.DB(ctx).Where("user_id", id).Count()`. See [Counting](db.md#counting).
