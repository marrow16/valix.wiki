[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.obj.unknownProperties)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.arr.allowNulls)

## Tag: <code>obj.when:<em>condition</em></code> | <code>obj.when:[<em>condition</em>,...]</code>

### Purpose
Adds when condition(s) for the object or array - where condition is a condition token (that may have been set during validation)

The object/array is only validated when these conditions are met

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
    SubObj struct {
        Foo string `json:"foo" v8n:"required"`
    } `json:"sub" v8n:"obj.when:METHOD_POST"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    my := &MyRequest{}

    req := buildSimulatedHttpReq("POST", `{"sub": {}}`)
    ok, violations, _ := MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("PATCH", `{"sub": {}}`)
    ok, violations, _ = MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("PUT", `{"sub": {}}`)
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
[try on go-playground](https://go.dev/play/p/6AwCfd1rJ4-)

</details>
