[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.ConstraintSet)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.DatetimeFuture)

## Constraint: `DatetimeDayOfWeek`

### Description
Check that a date (represented as string or time.Time) is an allowed day of the week

### V8n Tag Abbreviation
  `dtdow`

### Fields
| Field     | Type   | Description                                                                                                                                                                                                                          |
|-----------|--------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Days`    | string | is the allowed days (of the week) expressed as a string of allowed week day numbers (in any order)<br>Where 0 = Sunday, e.g. `"06"` (or `"60"`) allows Sunday or Saturday<br>or to allow only 'working days' of the week - `"12345"` |
| `Message` | string | the violation message to be used if the constraint fails.  If empty, the default message is used                                                                                                                                     |
| `Stop`    | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails                                                                                                                                   |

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
            "preferredDeliveryDate": {
                Type: valix.JsonDatetime,
                Constraints: valix.Constraints{
                    &valix.DatetimeDayOfWeek{
                        Days:    "12345",
                        Message: "Sorry, we can only deliver Monday to Friday",
                    },
                },
            },
        },
    }

    obj := `{"preferredDeliveryDate": "2022-09-25T10:00:00"}`
    ok, violations, _ := validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"preferredDeliveryDate": "2022-09-26T10:00:00"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/Q0LD22mvpt6)

</details>

<details>
    <summary><strong>Struct v8n tag example...</strong></summary>

```go
package main

import (
    "fmt"
    "time"

    "github.com/marrow16/valix"
)

type MyStruct struct {
    PreferredDeliveryDate *time.Time `json:"preferredDeliveryDate" v8n:"&dtdow{Days:\"12345\", Message: \"Sorry, we can only deliver Monday to Friday\"}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    obj := `{"preferredDeliveryDate": "2022-09-25T10:00:00"}`
    ok, violations, _ := validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"preferredDeliveryDate": "2022-09-26T10:00:00"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/1lIo5VllVJp)

</details>