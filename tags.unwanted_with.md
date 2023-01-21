[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.unwanted)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.when)

## Tag: `unwanted_with:<expr>` | `-:<expr>`

### Purpose
Specifies the property is unwanted according to the presence/non-presence of other properties (as determined by the expr)

You can also control the violation message used when the property is present but unwanted using an `unwanted_with_msg:` or `-msg:` tag token

### Examples
<details>
    <summary><strong>Basic usage example...</strong></summary>
    The following example demonstrates having three properties (<code>Foo</code>, <code>Bar</code> & <code>Baz</code>) where only two of them can be specified together

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyRequest struct {
    Foo string `json:"foo" v8n:"unwanted_with:bar && baz"`
    Bar string `json:"bar" v8n:"unwanted_with:foo && baz"`
    Baz string `json:"baz" v8n:"unwanted_with:foo && bar"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    ok, violations, _ := MyRequestValidator.ValidateString(`{}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"foo": "is present"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"bar": "is present"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"baz": "is present"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"foo": "is present", "bar": "is present"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"foo": "is present", "bar": "is present", "baz": "is present"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/7kTEGOAl0Az)

</details>
