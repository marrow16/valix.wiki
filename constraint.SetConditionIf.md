[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.SetConditionFrom)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.SetConditionOnType)

## Constraint: `SetConditionIf`

### Description
Is a special constraint that wraps another constraint and sets a condition based on whether that wrapped constraint is ok or fails

_Note: the wrapped constraint cannot add any violations and cannot stop the validation (i.e. it is called 'silently')_


### V8n Tag Abbreviation
  `cif`

### Fields
| Field        | Type       | Description                                                                                                                                                                                                              |
|--------------|------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Constraint` | Constraint | is the wrapped constraint to be checked<br>If this is nil, the `SetOk` condition is always set<br>_Note: the wrapped constraint cannot add any violations and cannot stop the validation (i.e. it is called 'silently')_ |
| `SetOk`      | string     | is the condition to set if the wrapped constraint is ok<br>_Note: if this is an empty string - no condition is set_                                                                                                      |
| `SetFail`    | string     | is the condition to set if the wrapped constraint fails<br>_Note: if this is an empty string - no condition is set_                                                                                                      |
| `Parent`     | bool       | by default, conditions are set on the current property or object - but specifying  true for this field means the condition is set on the parent object too                                                               |
| `Global`     | bool       | setting this field to true means the condition is set for the entire validator context                                                                                                                                   |

### Examples

<details>
    <summary><strong>Using <code>SetConditionIf</code> followed by a conditional constraint...</strong></summary>

The following examples show using `SetConditionIf` to determine if a value is all uppercase followed by a conditional constraint that is only checked when the value is _not_ all uppercase... 
```go
package main

import (
    "fmt"
    "regexp"

    "github.com/marrow16/valix"
)

func main() {
    validator := &valix.Validator{
        Properties: valix.Properties{
            "foo": {
                Type: valix.JsonString,
                Constraints: valix.Constraints{
                    &valix.SetConditionIf{
                        Constraint: &valix.StringUppercase{},
                        SetFail:    "NOT_ALL_UPPER",
                    },
                    &valix.ConditionalConstraint{
                        When: []string{"NOT_ALL_UPPER"},
                        Constraint: &valix.StringPattern{
                            Regexp:  *regexp.MustCompile("^[A-Z]"),
                            Message: "Must start with uppercase letter when not all uppercase",
                        },
                    },
                },
            },
        },
    }

    obj := `{"foo": "this is not all UPPERCASE and doesn't start with a an uppercase letter"}`
    ok, violations, _ := validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"foo": "This is not all UPPERCASE but does start with a an uppercase letter"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"foo": "0 ALL UPPERCASE BUT STARTS WITH DIGIT IS OK"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"foo": "0 Not ALL UPPERCASE BUT STARTS WITH DIGIT IS OK"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/53jjeeGSZ0e)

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
    Foo string `json:"foo" v8n:"&cif{con:&strupper, fail:'NOT_ALL_UPPER'},&[NOT_ALL_UPPER]strpatt{Regexp:'^[A-Z]',Msg:'Must start with uppercase letter when not all uppercase'}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    obj := `{"foo": "this is not all UPPERCASE and doesn't start with a an uppercase letter"}`
    ok, violations, _ := validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"foo": "This is not all UPPERCASE but does start with a an uppercase letter"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"foo": "0 ALL UPPERCASE BUT STARTS WITH DIGIT IS OK"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"foo": "0 Not ALL UPPERCASE BUT STARTS WITH DIGIT IS OK"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/wQiQPKm068n)

</details>
