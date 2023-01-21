[![Prev](https://img.shields.io/badge/%3cPrev-lightgrey)](Tags-Reference)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.mandatory)

## Tag: `constraint`

### Purpose
Adds a constraint to the property

Constraints can be specified in v8n tags in several ways...
<table>
    <tr>
        <td>
            <code>&<em>constraint-name</em>{<em>fields...</em>}</code>
        </td>
    </tr>
    <tr></tr>
    <tr>
        <td>
            <code>constraint:<em>constraint-name</em>{<em>fields...</em>}</code>
        </td>
    </tr>
    <tr></tr>
    <tr>
        <td>
            <code>constraints:[<em>constraint-name</em>{<em>fields...</em>}, <em>constraint-name</em>{<em>fields...</em>}, ...]</code>
        </td>
    </tr>
    <tr></tr>
    <tr>
        <td>
            <code>&[<em>condition,...</em>]<em>constraint-name</em>{<em>fields...</em>}</code>
        </td>
    </tr>
    <tr></tr>
    <tr>
        <td>
            <code>&amp;&lt;<em>expr</em>&gt;<em>constraint-name</em>{<em>fields...</em>}</code>
        </td>
    </tr>
</table>

For a constraint prefixed with `[condition]` or `<expr>`, the constraint is actually wrapped within a [ConditionalConstraint](constraint.ConditionalConstraint)   

### Examples
<details>
    <summary><strong>All of these are equivalent...</strong></summary>

```go
type Example1 struct {
    Field string `json:"field" v8n:"constraint:StringNotEmpty, constraint:StringNotBlank"`
}
type Example2 struct {
    Field string `json:"field" v8n:"&StringNotEmpty, &StringNotBlank"`
}
type Example3 struct {
    Field string `json:"field" v8n:"constraints:[StringNotEmpty,StringNotBlank]"`
}
type Example4 struct {
    Field string `json:"field" v8n:"constraint:strne, constraint:strnb"`
}
type Example5 struct {
    Field string `json:"field" v8n:"&strne, &strnb"`
}
type Example6 struct {
    Field string `json:"field" v8n:"constraints:[strne,strnb]"`
}
```

</details>
<br>
<details>
    <summary><strong>Conditional constraints...</strong></summary>

The following example shows a constraint that is only checked when a specific condition is met
```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
    "net/http"
    "strings"
)

type MyRequest struct {
    Foo string `json:"foo" v8n:"&[METHOD_POST]StringNotEmpty"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    my := &MyRequest{}

    req := buildSimulatedHttpReq("PUT", `{"foo": ""}`)
    ok, violations, _ := MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq("POST", `{"foo": ""}`)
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
[try on go-playground](https://go.dev/play/p/qSpJnq897xC)

</details>
<br>

<details>
    <summary><strong>Other properties expression conditional...</strong></summary>

The following example shows a constraint on a property `address` that is only checked when another property `name` is present
```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
    "net/http"
    "strings"
)

type MyRequest struct {
    Name    string `json:"name"`
    Address string `json:"address" v8n:"&<name>StringNotBlank"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    my := &MyRequest{}

    req := buildSimulatedHttpReq(`{"address": ""}`)
    ok, violations, _ := MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq(`{"name": "Bilbo", "address": ""}`)
    ok, violations, _ = MyRequestValidator.RequestValidateInto(req, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}

func buildSimulatedHttpReq(body string) *http.Request {
    req, _ := http.NewRequest("POST", "example.com/test", strings.NewReader(body))
    return req
}
```
[try on go-playground](https://go.dev/play/p/3F1x1cNl2UF)

</details>
