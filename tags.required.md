[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.order)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.required_with)

## Tag: `required` | `required:condition`

#### see also: [mandatory](tags.mandatory)

### Purpose
Specifies the JSON property must be present or must be present under specified conditions

### Examples
<details>
    <summary><strong>Simple must be present property...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
)

type MyRequest struct {
    Name string `json:"name" v8n:"required"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    ok, violations, _ := MyRequestValidator.ValidateString(`{}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"name": "Bilbo"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/4V9_OtSJWM1)

</details>
<br>
<details>
    <summary><strong>Conditional mandatory...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
    "net/http"
    "strings"
)

type MyRequest struct {
    Name string `json:"name" v8n:"required:METHOD_POST"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    my := &MyRequest{}

    req := buildSimulatedHttpReq("PUT", `{}`)
    ok, violations, _ := MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("POST", `{}`)
    ok, violations, _ = MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("POST", `{"name": "Bilbo"}`)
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
[try on go-payground](https://go.dev/play/p/XK8R-MdRHnq)

</details>
