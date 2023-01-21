[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringMaxLength)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringNoControlCharacters)

## Constraint: `StringMinLength`

### Description
Check that a string has a minimum length

_Note: By default, this constraint is non-strict - if the value being checked is not a string, this constraint does not fail (unless the `Strict` field is set)_

### V8n Tag Abbreviation
  `strmin`

### Fields
| Field               | Type   | Description                                                                                                                                             |
|---------------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Value`             | int    | the minimum length value                                                                                                                                |
| `ExclusiveMin`      | bool   | if set to true, specifies the minimum value is exclusive                                                                                                |
| `UseRuneLen`        | bool   | if set to true, uses the rune length (true Unicode length) to check length of string                                                                    |
| `NormalisationForm` | string | is the optional unicode normalisation form to be used prior to checking length (no unicode normalisation is performed if this is empty or unknown form) |
| `Message`           | string | the violation message to be used if the constraint fails.  If empty, the default message is used                                                        |
| `Stop`              | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails                                                      |
| `Strict`            | bool   | when set to true, fails if the value being checked is not a correct type                                                                                |

### Examples
<details>
    <summary><strong>Programmatic example...</strong></summary>

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

func main() {
    validator := &valix.Validator{
        Properties: valix.Properties{
            "foo": {
                Type: valix.JsonString,
                Constraints: valix.Constraints{
                    &valix.StringMinLength{
                        Value: 5,
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": "aaaa"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "aaaaaa"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/8FwHLEiITy_V)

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
    Foo string `json:"foo" v8n:"&strmin{value:5}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"foo": "aaaa"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": "aaaaaa"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/aiZO4Uvtw_p)

</details>
