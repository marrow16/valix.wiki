[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringValidISODatetime)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringValidJson)

## Constraint: `StringValidISODuration`

### Description
Check that a string value is a valid ISO8601 Duration

### V8n Tag Abbreviation
  `strisodur`

### Fields
| Field              | Type   | Description                                                                                        |
|--------------------|--------|----------------------------------------------------------------------------------------------------|
| `DisallowNegative` | bool   | if set, disallows negative durations (e.g. "-P1Y")                                                 |
| `Message`          | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`             | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |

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
        UseNumber: true,
        Properties: valix.Properties{
            "foo": {
                Type: valix.JsonString,
                Constraints: valix.Constraints{
                    &valix.StringValidISODuration{},
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": "not a valid duration"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "P1Y2M3DT4H5M6S"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/pXyv3yTYqOW)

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
    Foo string `json:"foo" v8n:"&strisodur"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{})

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"foo": "not a valid duration"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": "P1Y2M3DT4H5M6S"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/7M1mzKH9Drq)

</details>
