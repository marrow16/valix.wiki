[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringGreaterThanOrEqualOther)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringLength)

## Constraint: `StringGreaterThanOther`

### Description
Check that a string value is greater than another named property value

_Note: this constraint is strict - if either property value is not a string then this constraint fails_

### V8n Tag Abbreviation
  `strgto`

### Fields
| Field             | Type   | Description                                                                                        |
|-------------------|--------|----------------------------------------------------------------------------------------------------|
| `PropertyName`    | string | the property name of the other value to compare against                                            |
| `CaseInsensitive` | bool   | when set, the comparison is case-insensitive                                                       |
| `Message`         | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`            | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |

Note: the `PropertyName` field can also be JSON dot notation path - where leading dots allow traversal up
the object tree and names, separated by dots, allow traversal down the object tree.<br>
A single dot at start is equivalent to no starting dot (i.e. a property name at the same level)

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
            "start": {
                Type: valix.JsonString,
            },
            "end": {
                Type: valix.JsonString,
                Constraints: valix.Constraints{
                    &valix.StringGreaterThanOther{
                        PropertyName:    "start",
                        CaseInsensitive: true,
                    },
                },
            },
        },
    }

    obj := `{"start": "b", "end": "a"}`
    ok, violations, _ := validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"start": "b", "end": "b"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"start": "b", "end": "Baa"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/2j3XixuPXX9)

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
    Start string `json:"start"`
    End   string `json:"end" v8n:"&strgto{property:'start', insensitive:true}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    obj := `{"start": "b", "end": "a"}`
    ok, violations, _ := validator.ValidateStringInto(obj, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"start": "b", "end": "B"}`
    ok, violations, _ = validator.ValidateStringInto(obj, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"start": "b", "end": "Baa"}`
    ok, violations, _ = validator.ValidateStringInto(obj, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/612XUVO_ji-)

</details>

<details>
    <summary><strong>With relative array value...</strong></summary>

```go
package main

import (
    "fmt"
    "net/http"
    "strings"

    "github.com/marrow16/valix"
)

type StringsRequest struct {
    Strings []string `json:"strings" v8n:"type:array,&aof{Type:'string', Constraints:[&acond{When:'!first', Constraint:&strgto{PropertyName:'[-1]',insensitive:true,Msg:'Must be greater or equal to previous'}}]}"`
}

var stringsReqValidator = valix.MustCompileValidatorFor(StringsRequest{}, nil)

func main() {
    stringsRequest := &StringsRequest{}

    req := buildSimulatedHttpReq(`{"strings":["b","b","c"]}`)
    ok, violations, _ := stringsReqValidator.RequestValidateInto(req, stringsRequest)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq(`{"strings":["b","C","Caa","D"]}`)
    ok, violations, _ = stringsReqValidator.RequestValidateInto(req, stringsRequest)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}

func buildSimulatedHttpReq(body string) *http.Request {
    req, _ := http.NewRequest("POST", "example.com/test", strings.NewReader(body))
    return req
}
```
[try on go-playground](https://go.dev/play/p/j3wELwgS16B)

</details>

<details>
    <summary><strong>With path traversal...</strong></summary>

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyStruct struct {
    Foo struct {
        Bar string `json:"bar" v8n:"&strgto{property:'..baz.qux',insensitive}"`
    } `json:"foo"`
    Baz struct {
        Qux string `json:"qux"`
    } `json:"baz"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"foo": {"bar": "A"}, "baz": {"qux": "b"}}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": {"bar": "b"}, "baz": {"qux": "B"}}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"foo": {"bar": "b"}, "baz": {"qux": "A"}}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/NMuppFMP_Zd)

</details>
