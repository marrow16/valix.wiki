[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.when)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.obj.ignoreUnknownProperties)

## Tag: <code>obj.constraint:<em>constraint</em></code>

### Purpose
Sets a constraint on an entire object or array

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
    SubObj struct {
        Foo string `json:"foo"`
        Bar string `json:"bar"`
        Baz string `json:"baz"`
    } `json:"sub" v8n:"obj.constraint:Length{Min:2, Max: 2, Msg:'Sub must have exactly two properties'}"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    ok, violations, _ := MyRequestValidator.ValidateString(`{"sub": {}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"sub": {"foo": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"sub": {"foo": "", "bar": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"sub": {"bar": "", "baz": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/iHu-AK9EZMd)

</details>