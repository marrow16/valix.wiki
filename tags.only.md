[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.nullable)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.optional)

## Tag: `only` | `only:condition`

### Purpose
Specifies that the property must not be present with other properties (or must not be present with other properties under specified conditions)

### Examples
<details>
    <summary><strong>Basic example...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
)

type Example struct {
    Foo string `json:"foo" v8n:"only"`
    Bar string `json:"bar" v8n:"only"`
    Baz string `json:"baz" v8n:"only"`
}

var ExampleValidator = valix.MustCompileValidatorFor(Example{})

func main() {
    ok, violations, _ := ExampleValidator.ValidateString(`{"foo": "?", "bar": "?", "baz": "?"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = ExampleValidator.ValidateString(`{"foo": "?", "bar": "?"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = ExampleValidator.ValidateString(`{"foo": "?"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/CZr8ChRazg9)

</details>
<br>
<details>
    <summary><strong>With condition example...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
    "net/http"
    "strings"
)

type Example struct {
    Foo string `json:"foo" v8n:"only:METHOD_PATCH"`
    Bar string `json:"bar" v8n:"only:METHOD_PATCH"`
    Baz string `json:"baz" v8n:"only:METHOD_PATCH"`
}

var ExampleValidator = valix.MustCompileValidatorFor(Example{})

func main() {
    eg := &Example{}

    req := buildSimulatedHttpReq("POST", `{"foo": "?", "bar": "?", "baz": "?"}`)
    ok, violations, _ := ExampleValidator.RequestValidateInto(req, eg)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("PATCH", `{"foo": "?", "bar": "?", "baz": "?"}`)
    ok, violations, _ = ExampleValidator.RequestValidateInto(req, eg)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("PATCH", `{"foo": "?"}`)
    ok, violations, _ = ExampleValidator.RequestValidateInto(req, eg)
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
[try on go-playground](https://go.dev/play/p/HKNoHmmwj95)

</details>
