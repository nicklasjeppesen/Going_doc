# Collections

- [Introduction](#introduction)
- [Working with a collection](#working-with-a-collection)
- [Methods](#methods)
  - [Add](#add)
  - [Reverse](#reverse)
  - [ToJson](#tojson)
- [Your own collections](#your-own-collections)


## Introduction

A query that finds several rows returns a `Collection[T]`. It is an ordinary Go slice with three extra methods:

```go
type Collection[T any] []T
```

You get one from:

| Call | Returns |
|------|---------|
| `User{}.DB(ctx).Get()` | `Collection[*User]` |
| `page.Items` after pagination | `Collection[*User]` |
| `user.Posts().Items()` on a has-many or many-to-many relationship | `Collection[*Post]` |

See [Database](db.md) and [Relationships](relationships.md) for the queries.


## Working with a collection

Everything that works on a slice works on a collection: `range`, `len`, indexing, `append` and Go's `slices` package.

```go
users := User{}.DB(ctx).OrderBy("name").Get()

for _, user := range users {
    fmt.Println(user.Name)
}

if len(users) == 0 {
    fmt.Println("No users")
}

// Keep the active ones
active := slices.DeleteFunc(slices.Clone(users), func(user *User) bool {
    return !user.Active
})
```

`slices.DeleteFunc` changes the slice it is given, so clone the collection first if you still need all of it.

Filter and sort in the query (`Where`, `OrderBy`, `OrderByDesc`) when you can. A collection holds every row in memory.


## Methods

### Add

`Add` returns a collection with the items at the end. As with `append`, use the result:

```go
users = users.Add(anna, bent)
```

It doesn't save anything in the database.

### Reverse

`Reverse` returns a new collection in the opposite order and leaves the original alone. Use it when you fetch the newest rows but show the oldest first, such as in a chat:

```go
messages := Message{}.DB(ctx).OrderByDesc("id").Limit(50).Get().Reverse()
```

### ToJson

`ToJson` returns a `[]any` that is ready to be turned into JSON. An item with a `ToJson() map[string]any` method, which every model has, is converted with it, so fields with `hidden:"true"` are left out. Other items are used as they are.

You rarely call it yourself: `Response.PrintJson` does it for you.

```go
return Response.PrintJson(users)
```

`json.Marshal(users)` does **not** call `ToJson`, and it knows nothing about `hidden:"true"`. Use `PrintJson`, or `json.Marshal(users.ToJson())`.


## Your own collections

The type is in `super/collections` and holds any type:

```go
import "github.com/nicklasjeppesen/going_internal/super/collections"

names := collections.Collection[string]{"Anna", "Bent"}
names = names.Add("Carla")

fmt.Println(names.Reverse()) // [Carla Bent Anna]
```
