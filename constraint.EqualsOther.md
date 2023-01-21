[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.DatetimeYearsOld)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.FailingConstraint)

## Constraint: `EqualsOther`

### Description
Check that a property value equals the value of another named property

### V8n Tag Abbreviation
  `eqo`

### Fields
| Field          | Type   | Description                                                                                                                                                                                                                                                                                                                                             |
|----------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PropertyName` | string | the property name of the other value to compare against<br><br>Note: the PropertyName can also be JSON dot notation path - where leading dots allow traversal up the object tree and names, separated by dots, allow traversal down the object tree.<br>A single dot at start is equivalent to no starting dot (i.e. a property name at the same level) |
| `Message`      | string | the violation message to be used if the constraint fails.  If empty, the default message is used                                                                                                                                                                                                                                                        |
| `Stop`         | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails                                                                                                                                                                                                                                                      |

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
                Type:      valix.JsonAny,
                Mandatory: true,
                Constraints: valix.Constraints{
                    &valix.EqualsOther{
                        PropertyName: "other",
                    },
                },
            },
            "other": {
                Type:      valix.JsonAny,
                Mandatory: true,
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": "aaa", "other": "bbb"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "aaa", "other": "aaa"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "aaa", "other": {"someSubProperty": "aaa"}}}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": {"someSubProperty": "bbb"}, "other": {"someSubProperty": "aaa"}}}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": {"someSubProperty": "aaa"}, "other": {"someSubProperty": "aaa"}}}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/MWjSwEoHDtd)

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
    Foo   interface{} `json:"foo" v8n:"&eqo{PropertyName:'other'}"`
    Other interface{} `json:"other"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    ok, violations, _ := validator.ValidateString(`{"foo": "aaa", "other": "bbb"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "aaa", "other": "aaa"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "aaa", "other": {"someSubProperty": "aaa"}}}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": {"someSubProperty": "bbb"}, "other": {"someSubProperty": "aaa"}}}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": {"someSubProperty": "aaa"}, "other": {"someSubProperty": "aaa"}}}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/7umD0QQLVZN)

</details>
