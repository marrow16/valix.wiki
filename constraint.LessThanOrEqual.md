[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.LessThan)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.LessThanOrEqualOther)

## Constraint: `LessThanOrEqual`

### Description
Check that a numeric value is less than or equal to a specified value

_Note: This constraint is stricter than Minimum, Maximum and Range constraints in that if the property value is not a numeric then this constraint fails_


### V8n Tag Abbreviation
  `lte`

### Fields
| Field     | Type   | Description                                                                                        |
|-----------|--------|----------------------------------------------------------------------------------------------------|
| `Value`   | flot64 | the value to compare against                                                                       |
| `Message` | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`    | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |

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
                Type: valix.JsonNumber,
                Constraints: valix.Constraints{
                    &valix.LessThanOrEqual{
                        Value: 10,
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": 15.0}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": 10}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": 9.999}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/ui6idPIuSwl)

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
    Foo float64 `json:"foo" v8n:"&lte{10}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"foo": 15.0}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": 10}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": 9.999}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/OoKmxohp8lG)

</details>
