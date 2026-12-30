# Validation

- [Introduction](#introduction)
- [Basic validation](#basic-validation)
- [Validation in controller](#validation-in-controller)
- [Values that don't fit the field](#values-that-dont-fit-the-field)
- [Error messages](#error-messages)
- [Registering custom validation rules](#registering-custom-validation-rules)
- [Custom per-struct validation](#custom-per-struct-validation)


## Introduction

This section describes how to use validation to validate input from the user. Going uses the [go-playground/validator](https://github.com/go-playground/validator) package with customizable error messages loaded from a JSON configuration file.


## Basic validation

Add `validate` struct tags to your fields. The validation is powered by `go-playground/validator`:

```go
type InputStore struct {
    Id    int64  `json:"id" validate:"number,required,min=30"`
    Name  string `json:"name" validate:"required"`
    Email string `json:"email" validate:"required,email"`
}
```

Common validation tags:
- `required` - Field must be present
- `email` - Must be a valid email
- `min=X` / `max=X` - Minimum/maximum value or length
- `number` - Must be a number
- `oneof=a b c` - Must be one of the specified values

See the [validator documentation](https://github.com/go-playground/validator) for all available tags.


## Validation in controller

When using `RequestBodybase[T]`, call `Validate()` to validate the input:

```go
func (c *TestController) Store(r request.RequestBodybase[*InputStore]) Result {
    if result := r.Validate(); result.HasError {
        // Validation failed
        return Response.WithErrors(result.GetErrors()).Back()
    }
    // Validation passed, use r.Body
    return Response.PrintJson(r.Body)
}
```

`Response` functions only build the reply, so remember `return`: without it the user gets an empty page. See [Response](response.md).

`Validate()` returns a `*Result[T]` with:
- `HasError` - Whether validation failed
- `Errors` - Map of field names to lists of error messages


## Values that don't fit the field

A form can hold a value that the Go field can't, such as `abc` for an `int64`. Going then answers for you, and the method doesn't run (from v0.1.30):

- **A browser** goes back to the form, with the error at the field and the old input, as with `Response.WithErrors(…).Back()`. The other errors in the form are shown too.
- **Other callers** get 422 with the errors as JSON: `{"errors": {"age": ["Must be a number"]}}`. That goes for a request without `text/html` in `Accept`, or with an `X-Requested-With` header.

The message is the one for the rule the value breaks. Add all three to `rules.json`:

| The field is | Rule |
|--------------|------|
| A number | `numeric` |
| A `bool` | `boolean` |
| A `time.Time` | `datetime` |

You can write one for a single field as well, with a key such as `"Id.numeric"`, see [Field-specific messages](#field-specific-messages).

This is for forms. JSON with a wrong type, such as `{"age": "abc"}`, still gets 400. Before v0.1.30 a form got 400 too, with a technical text on an empty page.


## Error messages

Going uses a `rules.json` file (at `internal/resources/rules/rules.json`) to define custom error messages. This allows you to provide human-readable error messages instead of the default validator messages.

### Default messages

Set default messages for each validation tag:

```json
{
    "default_messages": {
        "required": "The {field} field is required",
        "email": "Please enter a valid email address",
        "min": "The {field} must be at least {param} characters",
        "numeric": "Must be a number",
        "boolean": "Must be yes or no",
        "datetime": "Not a valid date or time"
    }
}
```

A rule without a message gives the text `Ugyldig værdi for regel 'min'`, with the name of the rule. An app without a `rules.json` gets it for every rule. Before v0.1.30 such an app panicked at the first error.

### Field-specific messages

Override messages for specific struct fields. The key is the name of the Go field (not the JSON name) and the tag:

```json
{
    "field_messages": {
        "InputStore": {
            "Email.required": "Email address is required for registration",
            "Email.email": "Please enter a valid email address"
        }
    }
}
```

### Registering custom validation rules

Register custom validation rules at startup using `RegisterValidation()`:

```go
import "github.com/nicklasjeppesen/going_internal/super/validation"

func init() {
    validation.RegisterValidation("even", func(fl validator.FieldLevel) bool {
        value := fl.Field().Int()
        return value%2 == 0
    })
}
```

Then use the custom tag in your struct:

```go
type Input struct {
    Number int64 `json:"number" validate:"even"`
}
```


## Custom per-struct validation

For complex business logic rules, implement the `Validator` interface on your struct:

```go
type InputStore struct {
    Id    int64  `json:"id" validate:"number,required"`
    Name  string `json:"name" validate:"required"`
    Email string `json:"email" validate:"required"`
}

func (i *InputStore) Validate() error {
    if i.Id <= 30 {
        return errors.New("Id value must be minimum 30")
    }
    return nil
}
```

This method is called after the struct tag validation, allowing you to add business rules like database lookups or cross-field validation.
