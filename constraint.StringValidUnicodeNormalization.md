[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringValidToken)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringValidUuid)

## Constraint: `StringValidUnicodeNormalization`

### Description
Check that a string has the correct Unicode normalization form

_Note: By default, this constraint is non-strict - if the value being checked is not a string, this constraint does not fail (unless the `Strict` field is set)_

### V8n Tag Abbreviation
  `struninorm`

### Fields
| Field     | Type   | Description                                                                                        |
|-----------|--------|----------------------------------------------------------------------------------------------------|
| `Form`    | string | the normalization form required - i.e. "NFC", "NFKC", "NFD" or "NFKD"                              |
| `Message` | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`    | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |
| `Strict`  | bool   | when set to true, fails if the value being checked is not a correct type                           |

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
                    &valix.StringValidUnicodeNormalization{
                        Form: "NFC",
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString("{\"foo\": \"Franc\u0327aise\"}")
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString("{\"foo\": \"Fran\u00E7aise\"}")
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/i7oS-ExBOl0)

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
    Foo string `json:"foo" v8n:"&struninorm{'NFC'}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{})

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto("{\"foo\": \"Franc\u0327aise\"}", my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto("{\"foo\": \"Fran\u00E7aise\"}", my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/72Vq5HExi1k)

</details>
