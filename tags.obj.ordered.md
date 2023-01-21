[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.obj.ignoreUnknownProperties)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.obj.unknownProperties)

## Tag: `obj.ordered`

### Purpose
Sets the object validator to check properties in order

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
        Foo string `json:"foo" v8n:"required"`
        Bar string `json:"bar" v8n:"required"`
        Baz string `json:"baz" v8n:"required"`
    } `json:"sub" v8n:"obj.ordered"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{}, valix.OptionStopOnFirst)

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

    ok, violations, _ = MyRequestValidator.ValidateString(`{"sub": {"bar": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"sub": {"baz": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/cyrMPtPOejB)

</details>
