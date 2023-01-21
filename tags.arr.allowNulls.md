[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.obj.when)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-lightgrey)](Tags-Reference)

## Tag: `arr.allowNulls`

### Purpose
For array (slice) fields, specifies that array elements can be null

### Examples
<details>
    <summary><strong>Basic usage example...</strong></summary>

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyRequest struct {
    SubSlice []*struct {
        Foo string `json:"foo" v8n:"required"`
    } `json:"subs"`
}
type MyRequest2 struct {
    SubSlice []*struct {
        Foo string `json:"foo" v8n:"required"`
    } `json:"subs" v8n:"arr.allowNulls"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})
var MyRequest2Validator = valix.MustCompileValidatorFor(MyRequest2{})

func main() {
    ok, violations, _ := MyRequestValidator.ValidateString(`{"subs": [null]}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
    ok, violations, _ = MyRequest2Validator.ValidateString(`{"subs": [null]}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"subs": [null, {"foo": ""}]}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
    ok, violations, _ = MyRequest2Validator.ValidateString(`{"subs": [null, {"foo": ""}]}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/jAfq_7O_1MD)

</details>