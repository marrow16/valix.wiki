[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.ConditionalConstraint)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.DatetimeDayOfWeek)

## Constraint: `ConstraintSet`

### Description

Is a special constraint that contains other constraints<br>
The contained constraints are checked sequentially but the overall set stops on the first failing constraint

### V8n Tag Abbreviation
`set`

### Fields
| Field         | Type         | Description                                                                                                                                                    |
|---------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Constraints` | []Constraint | is the slice of constraints within the set                                                                                                                     |
| `OneOf`       | bool         | when set to true, specifies that the constraint set should pass just one of the contained constraints (rather than all of them)                                |
| `Message`     | string       | is the violation message to be used if any of the constraints fail<br>If the message is empty, the message from the first failing contained constraint is used |
| `Stop`        | bool         | when set to true, prevents further validation checks on the property if this constraint set fails                                                              |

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
                    &valix.ConstraintSet{
                        Constraints: valix.Constraints{
                            &valix.StringUppercase{},
                            &valix.StringLowercase{},
                        },
                        OneOf:   true,
                        Message: "Must be all uppercase or all lowercase",
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": "Mixed case"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "ALL UPPERCASE"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "all lowercase"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/KKtEY_txOkI)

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
    Foo string `json:"foo" v8n:"&set{constraints:[&StringUppercase,&StringLowercase],one,msg:'Must be all uppercase or all lowercase'}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    ok, violations, _ := validator.ValidateString(`{"foo": "Mixed case"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "ALL UPPERCASE"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "all lowercase"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/WKq-qV588z4)

</details>