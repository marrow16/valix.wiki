## Constraint: `StringEndsWith`

### Description
Check that a string ends with a given suffix

_Note: By default, this constraint is non-strict - if the value being checked is not a string, this constraint does not fail (unless the `Strict` field is set)_

### Abbreviations
  `ends`

### Fields
| Field             | Type     | Description                                                                                        |
|-------------------|----------|----------------------------------------------------------------------------------------------------|
| `Value`           | string   | the value to check that the string ends with                                                       |
| `Values`          | []string | multiple additional values that the string may end with                                            |
| `CaseInsensitive` | bool     | whether the check is case-insensitive (by default, the check is case-sensitive)                    |
| `Not`             | bool     | whether the check is NOT-ed (i.e. checks that the string does not end with)                        |
| `Message`         | string   | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`            | bool     | when set to true, Stop prevents further validation checks on the property if this constraint fails |
| `Strict`          | bool     | when set to true, fails if the value being checked is not a correct type                           |

### Examples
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
                    &valix.StringEndsWith{
                        Value:           "foo",
                        CaseInsensitive: true,
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"foo": "there isn't a foo at the end of this'"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"foo": "this is ended with foo"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/u1XIMrEXZ6c)

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyStruct struct {
    Foo string `json:"foo" v8n:"&ends{Value:'foo', insensitive:true}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"foo": "there isn't a foo at the end of this"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": "this is ended with foo"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/4eO3_B1NvJ3)