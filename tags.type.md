[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.stop_on_first)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.unwanted)

## Tag: <code>type:<em>type</em></code>

### Purpose
Specifies (overrides) the type expected for the JSON property value

Where <code><em>type</em></code> is one of:
* `string`
* `number`
* `integer`
* `boolean`
* `object`
* `array`
* `datetime` _(string containing ISO datetime)_
* `any`

_When creating validators from structs, Valix is normally able to detect basic types - the `type` tag is provided where for situations where the type cannot be detected or needs to be overridden_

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
    Foo interface{} `json:"foo" v8n:"type:any, notNull, required"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    my := &MyRequest{}

    ok, violations, _ := MyRequestValidator.ValidateStringInto(`{"foo": null}`, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateStringInto(`{"foo": "string value"}`, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateStringInto(`{"foo": ["array item"]}`, my)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/9WW3zRyWubD)

</details>
