[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.required_with)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.type)

## Tag: `stop_on_first` | `stop1st`

### Purpose
Specifies that property validation should stop at the first constraint violation found

_Note: This would be the equivalent of setting `Stop` on each constraint_

### Examples
<details>
    <summary><strong>Basic usage example...</strong></summary>
    The following example shows a property <code>Foo</code> that will fail if the string value is empty, or is blank or does not have a minimum length of 1.  But because the <code>stop_on_first</code> tag is used, only the first violation is reported

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyRequest struct {
    Foo string `json:"foo" v8n:"stop_on_first, &StringNotBlank, &StringNotEmpty, &StringLength{Min:1}"`
}

var MyRequestValidator = valix.MustCompileValidatorFor(MyRequest{})

func main() {
    ok, violations, _ := MyRequestValidator.ValidateString(`{"foo": ""}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = MyRequestValidator.ValidateString(`{"foo": "ok"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/Lofwjezr7UT)

</details>