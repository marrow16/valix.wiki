[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.obj.ordered)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.obj.when)

## Tag: <code>obj.unknownProperties:<em>true</em>|<em>false</em></code>

#### see also: [ignoreUnknownProperties](tags.obj.ignoreUnknownProperties)

### Purpose
Sets whether an object is to allow/ignore (`true`) or disallow (`false`) unknown properties

_(By default, objects do not ignore unknown properties)_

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
    } `json:"sub" v8n:"obj.unknownProperties:true"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    ok, violations, _ := MyRequestValidator.ValidateString(`{"sub": {"foo": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"sub": {"unknown": ""}}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/vxRpWmHZPcu)

</details>