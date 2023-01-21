[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.only)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.order)

## Tag: `optional`

#### see also: _opposite of [mandatory](tags.mandatory) / [required](tags.required)_

### Purpose
Specifies the JSON property does not have to be present (opposite of `mandatory` / `required`)

### Examples
<details>
    <summary><strong>Basic usage example...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
)

type Example struct {
    Foo string `json:"foo" v8n:"optional"`
}

var ExampleValidator = valix.MustCompileValidatorFor(Example{})

func main() {
    ok, violations, _ := ExampleValidator.ValidateString(`{}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = ExampleValidator.ValidateString(`{"foo": "bar"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/r6mEiiZDqZw)

</details>
