[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.type)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.unwanted_with)

## Tag: `unwanted:condition` | `unwanted:[condition,...]`

### Purpose
Adds unwanted condition(s) for the property - where condition is a condition token (that may have been set during validation)

If the unwanted condition(s) is met but the property is present then this is a validation violation

### Examples
<details>
    <summary><strong>Basic usage example...</strong></summary>

```go
package main

import (
    "fmt"
    "net/http"
    "strings"

    "github.com/marrow16/valix"
)

type MyRequest struct {
    Foo string `json:"foo" v8n:"unwanted:METHOD_POST"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    my := &MyRequest{}

    req := buildSimulatedHttpReq("POST", `{"foo": ""}`)
    ok, violations, _ := MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("PATCH", `{"foo": ""}`)
    ok, violations, _ = MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("PUT", `{"foo": ""}`)
    ok, violations, _ = MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}

func buildSimulatedHttpReq(method string, body string) *http.Request {
    req, _ := http.NewRequest(method, "example.com/test", strings.NewReader(body))
    return req
}
```
[try on go-playground](https://go.dev/play/p/SkHMiY1p4hV)

</details>