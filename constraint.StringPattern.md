[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringNotEmpty)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringPresetPattern)

## Constraint: `StringPattern`

### Description
Check that a string matches a given regexp pattern

_Note: By default, this constraint is non-strict - if the value being checked is not a string, this constraint does not fail (unless the `Strict` field is set)_

### V8n Tag Abbreviation
  `strpatt`

### Fields
| Field     | Type          | Description                                                                                        |
|-----------|---------------|----------------------------------------------------------------------------------------------------|
| `Regexp`  | regexp.Regexp | the regexp pattern that the string value must match                                                |
| `Message` | string        | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`    | bool          | when set to true, Stop prevents further validation checks on the property if this constraint fails |
| `Strict`  | bool          | when set to true, fails if the value being checked is not a correct type                           |

### Examples
<details>
    <summary><strong>Programmatic example...</strong></summary>

```go
package main

import (
    "fmt"
    "regexp"

    "github.com/marrow16/valix"
)

func main() {
    validator := &valix.Validator{
        UseNumber: true,
        Properties: valix.Properties{
            "foo": {
                Type: valix.JsonString,
                Constraints: valix.Constraints{
                    &valix.StringPattern{
                        Regexp:  *regexp.MustCompile(`^[a-z_][a-z]*(?:[A-Z][a-z0-9]+)*[a-z0-9_]?$`),
                        Message: "String value must be camel case",
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": "AtestAtest"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "aTestaTest"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/-4XNP_x_9W7)

</details>

<details>
    <summary><strong>Struct v8n tag example...</strong></summary>

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyStruct struct {
    Foo string `json:"foo" v8n:"&strpatt{regexp:'^[a-z_][a-z]*(?:[A-Z][a-z0-9]+)*[a-z0-9_]?$', message:'String value must be camel case'}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"foo": "AtestAtest"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": "aTestaTest"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/B7V887AkuOR)

</details>
