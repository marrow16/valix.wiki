[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](tags.optional)
[![Home](https://img.shields.io/badge/Home-9cf)](Tags-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](tags.required)

## Tag: `order:n`

### Purpose
Specifies the order in which the property should be validated

If any of the properties have a non-zero order set - all properties are checked in order (by order and then name)

There are various reasons why properties might need to be checked in a specific order.  One common example is where  a property constraint sets a condition - and other properties then use that condition.

### Examples

<details>
    <summary><strong>Check properties in order and stop on first...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
)

type Example struct {
    Foo string `json:"foo" v8n:"order:0, required"`
    Bar string `json:"bar" v8n:"order:1, required"`
    Baz string `json:"baz" v8n:"order:2, required"`
}

var ExampleValidator = valix.MustCompileValidatorFor(Example{}, valix.OptionStopOnFirst)

func main() {
    ok, violations, _ := ExampleValidator.ValidateString(`{}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = ExampleValidator.ValidateString(`{"baz": "?"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = ExampleValidator.ValidateString(`{"baz": "?", "bar": "?"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = ExampleValidator.ValidateString(`{"baz": "?", "bar": "?", "foo": "?"}`)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/fjg9hY2ASNk)

</details>
<br>
<details>
    <summary><strong>Property sets condition...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
)

type OrderRequest struct {
    // make sure the type is checked first - as other properties are conditional on it...
    Type     string `json:"type" v8n:"notNull,required,order:-1,&StringValidToken{Tokens:['tea','coffee']},&SetConditionFrom{Parent:true}"`
    Quantity int    `json:"quantity" v8n:"notNull,required,&Positive{}"`
    // only relevant to type="tea"...
    Blend string `json:"blend" v8n:"when:tea,notNull,required,&StringValidToken{Tokens:['Earl Grey','English Breakfast','Masala Chai']}"`
    // only relevant to type="coffee"...
    Roast string `json:"roast" v8n:"when:coffee,notNull,required,&StringValidToken{Tokens:['light','medium','dark']}"`
}

var OrderRequestValidator = valix.MustCompileValidatorFor(OrderRequest{})

func main() {
    order := &OrderRequest{}

    ok, violations, _ := OrderRequestValidator.ValidateStringInto(`{"type": "?", "quantity": 1}`, order)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = OrderRequestValidator.ValidateStringInto(`{"type": "tea", "quantity": 1}`, order)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = OrderRequestValidator.ValidateStringInto(`{"type": "tea", "quantity": 1, "blend": "Earl Grey"}`, order)
    fmt.Printf("Validated ok: %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/X1Ear7kHGdu)

</details>