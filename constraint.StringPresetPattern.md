[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringPattern)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringStartsWith)

## Constraint: `StringPresetPattern`

### Description
Check that a string matches a given preset pattern

_Note: By default, this constraint is non-strict - if the value being checked is not a string, this constraint does not fail (unless the `Strict` field is set)_

### V8n Tag Abbreviation
`strpreset`

### Fields
| Field     | Type     | Description                                                                                                                                 |
|-----------|----------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `Preset`  | string   | the preset token (which must exist in the presets registry)<br>_Note: If the specified preset token does not exist - the constraint fails!_ |
| `Message` | string   | the violation message to be used if the constraint fails.  If empty, the default message is used                                            |
| `Stop`    | bool     | when set to true, Stop prevents further validation checks on the property if this constraint fails                                          |
| `Strict`  | bool     | when set to true, fails if the value being checked is not a correct type                                                                    |


#### Preset tokens
<table>
  <tr>
      <th>token</th>
      <th>message / description</th>
      <th>post check?</th>
  </tr>
  <tr>
      <td><code>alpha</code></td>
      <td>Value must be only alphabet characters (A-Z, a-z)</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>alphaNumeric</code></td>
      <td>Value must be only alphanumeric characters (A-Z, a-z, 0-9)</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>barcode</code></td>
      <td>
        Value must be a valid barcode<br>
        <em>Checks against EAN, ISBN, ISSN, UPC regexps and verifies using check digit</em>
      </td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>base64</code></td>
      <td>Value must be a valid base64 encoded string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>base64URL</code></td>
      <td>Value must be a valid base64 URL encoded string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>card</code></td>
      <td>Value must be a valid card number</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>cmyk</code></td>
      <td>
        Value must be a valid cmyk() color string<br>
        <em>(components as <code>0.162</code> or <code>16.2%</code>)</em>
      </td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>cmyk300</code></td>
      <td>
        Value must be a valid cmyk() color string (maximum 300%)<br>
        <em>Post-check ensures components do not exceed 300%</em><br>
        <em>(components as <code>0.162</code> or <code>16.2%</code>)</em>
      </td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>EAN</code></td>
      <td>
        Value must be a valid EAN code<br>
        <em>(EAN-8, 13, 14, 18 or 99)</em>
      </td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>EAN8</code></td>
      <td>Value must be a valid EAN-8 code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>EAN13</code></td>
      <td>Value must be a valid EAN-13 code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>DUN14</code></td>
      <td>Value must be a valid DUN-14 code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>EAN14</code></td>
      <td>Value must be a valid EAN-14 code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>EAN18</code></td>
      <td>Value must be a valid EAN-18 code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>EAN99</code></td>
      <td>Value must be a valid EAN-99 code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>e164</code></td>
      <td>Value must be a valid E.164 code</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>hexadecimal</code></td>
      <td>Value must be a valid hexadecimal string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>hsl</code></td>
      <td>Value must be a valid hsl() color string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>hsla</code></td>
      <td>Value must be a valid hsla() color string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>htmlColor</code></td>
      <td>Value must be a valid HTML color string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>integer</code></td>
      <td>Value must be a valid integer string (characters 0-9)</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>ISBN</code></td>
      <td>Value must be a valid ISBN <em>(10 or 13 digit)</em></td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>ISBN10</code></td>
      <td>Value must be a valid ISBN <em>(10 digit only)</em></td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>ISBN13</code></td>
      <td>Value must be a valid ISBN <em>(13 digit only)</em></td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>ISSN</code></td>
      <td>Value must be a valid ISSN <em>(8 or 13 digit)</em></td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>ISSN13</code></td>
      <td>Value must be a valid ISSN <em>(13 digit only)</em></td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>ISSN8</code></td>
      <td>Value must be a valid ISSN <em>(8 digit only)</em></td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>numeric</code></td>
      <td>Value must be a valid number string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>numeric+e</code></td>
      <td>Value must be a valid number string<br><em>also allows scientific notation - e.g. <code>"1.2e34"</code></em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>numeric+x</code></td>
      <td>Value must be a valid number string<br><em>also allows scientific notation - e.g. <code>"1.2e34"</code>, or <code>"Inf"</code> or <code>"NaN"</code></em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>publication</code></td>
      <td>Value must be a valid ISBN or ISSN</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>rgb</code></td>
      <td>Value must be a valid rgb() color string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>rgba</code></td>
      <td>Value must be a valid rgba() color string</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>rgb-icc</code></td>
      <td>
        Value must be a valid rgb-icc() color string<br>
        <em>Post-check ensures components are correct</em>
      </td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>ULID</code></td>
      <td>Value must be a valid ULID</td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UPC</code></td>
      <td>Value must be a valid UPC code (UPC-A or UPC-E)</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>UPC-A</code></td>
      <td>Value must be a valid UPC-A code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>UPC-E</code></td>
      <td>Value must be a valid UPC-E code</td>
      <td>&#9989;</td>
  </tr>
  <tr>
      <td><code>uuid</code></td>
      <td>Value must be a valid UUID <em>(lowercase hex chars only)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UUID</code></td>
      <td>Value must be a valid UUID <em>(upper or lower hex chars)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>uuid1</code></td>
      <td>Value must be a valid UUID (Version 1) <em>(lowercase hex chars only)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UUID1</code></td>
      <td>Value must be a valid UUID (Version 1) <em>(upper or lower hex chars)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>uuid2</code></td>
      <td>Value must be a valid UUID (Version 2) <em>(lowercase hex chars only)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UUID2</code></td>
      <td>Value must be a valid UUID (Version 2) <em>(upper or lower hex chars)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>uuid3</code></td>
      <td>Value must be a valid UUID (Version 3) <em>(lowercase hex chars only)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UUID3</code></td>
      <td>Value must be a valid UUID (Version 3) <em>(upper or lower hex chars)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>uuid4</code></td>
      <td>Value must be a valid UUID (Version 4) <em>(lowercase hex chars only)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UUID4</code></td>
      <td>Value must be a valid UUID (Version 4) <em>(upper or lower hex chars)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>uuid5</code></td>
      <td>Value must be a valid UUID (Version 5) <em>(lowercase hex chars only)</em></td>
      <td>&#10005;</td>
  </tr>
  <tr>
      <td><code>UUID5</code></td>
      <td>Value must be a valid UUID (Version 5) <em>(upper or lower hex chars)</em></td>
      <td>&#10005;</td>
  </tr>
</table>
<em>Note: Post check indicates whether value is further checked after regexp match - for example, check digits on card numbers & barcodes</em>

The preset tokens can also be used as constraints within `v8n` tags - for example...
```go
type MyStruct struct {
    Foo `json:"foo" v8n:"&strpreset{preset:'publication'}"`
}
```
can be expressed as...
```go
type MyStruct struct {
    Foo `json:"foo" v8n:"&publication"`
}
```

### Examples
<details>
    <summary><strong>Programmatic example...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
)

func main() {
    validator := &valix.Validator{
        UseNumber: true,
        Properties: valix.Properties{
            "favouriteBook": {
                Type: valix.JsonString,
                Constraints: valix.Constraints{
                    &valix.StringPresetPattern{
                        Preset: valix.PresetPublication,
                    },
                },
            },
        },
    }

    ok, violations, _ := validator.ValidateString(`{"favouriteBook": "9780201733869"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"favouriteBook": "9770036873129"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"favouriteBook": "11448759"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"favouriteBook": "9780201733860"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"favouriteBook": "9770036873121"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateString(`{"favouriteBook": "1144875X"}`)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/qd8swRYiKmm)

</details>

<details>
    <summary><strong>Struct v8n tag example...</strong></summary>

```go
package main

import (
    "fmt"

    "github.com/marrow16/valix"
)

type MyStruct struct {
    FavouriteBook string `json:"favouriteBook" v8n:"&strpreset{preset:'publication'}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"favouriteBook": "9780201733869"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"favouriteBook": "9770036873129"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"favouriteBook": "11448759"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"favouriteBook": "9780201733860"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"favouriteBook": "9770036873121"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"favouriteBook": "1144875X"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/YpwjoU_wPpy)

</details>
<br>
<details>
    <summary><strong>Registering your own preset...</strong></summary>

```go
package main

import (
    "fmt"
    "regexp"

    "github.com/marrow16/valix"
)

type MyStruct struct {
    Hash string `json:"hash" v8n:"&sha256"`
}

var validator *valix.Validator

func init() {
    valix.RegisterPresetPattern("sha256", regexp.MustCompile("^[0-9a-f]{64}$"), "Must be a valid SHA384", nil, true)
    validator = valix.MustCompileValidatorFor(MyStruct{}, nil)
}

func main() {
    my := &MyStruct{}

    ok, violations, _ := validator.ValidateStringInto(`{"hash": "6f5902ac237024bdd0c176cb93063dc46f5902ac237024bdd0c176cb93063dc"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    ok, violations, _ = validator.ValidateStringInto(`{"hash": "6f5902ac237024bdd0c176cb93063dc46f5902ac237024bdd0c176cb93063dc4"}`, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/xXgzarroOHz)

</details>
