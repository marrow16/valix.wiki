[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.DatetimeGreaterThanOrEqualOther)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.DatetimeLessThan)

## Constraint: `DatetimeGreaterThanOther`

### Description
Check that a date/time (as an ISO string) value is greater than another named property value

Note: this constraint is strict - if either of the compared values is not a valid ISO datetime then this constraint fails

### V8n Tag Abbreviation
  `dtgto`

### Fields
| Field          | Type   | Description                                                                                                                                                   |
|----------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PropertyName` | string | the property name of the other value to compare against                                                                                                       |
| `ExcTime`      | bool   | when set to true, excludes the time when comparing.<br>Note: This also excludes the effect of any timezone offsets specified in either of the compared values |
| `Message`      | string | the violation message to be used if the constraint fails.  If empty, the default message is used                                                              |
| `Stop`         | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails                                                            |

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
        Properties: valix.Properties{
            "startDate": {
                Type: valix.JsonDatetime,
            },
            "endDate": {
                Type: valix.JsonDatetime,
                Constraints: valix.Constraints{
                    &valix.DatetimeGreaterThanOther{
                        PropertyName: "startDate",
                        ExcTime:      true,
                    },
                },
            },
        },
    }

    obj := `{"startDate": "2022-09-09", "endDate": "2022-09-08"}`
    ok, violations, _ := validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"startDate": "2022-09-08", "endDate": "2022-09-08"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"startDate": "2022-09-08", "endDate": "2022-09-09"}`
    ok, violations, _ = validator.ValidateString(obj)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/1JD0VkNmAHG)

</details>

<details>
    <summary><strong>Struct v8n tag example...</strong></summary>

```go
package main

import (
    "fmt"
    "github.com/marrow16/valix"
    "time"
)

type MyStruct struct {
    StartDate *time.Time `json:"startDate"`
    EndDate   *time.Time `json:"endDate" v8n:"&dtgto{PropertyName:'startDate'}"`
}

var validator = valix.MustCompileValidatorFor(MyStruct{}, nil)

func main() {
    my := &MyStruct{}

    obj := `{"startDate": "2022-09-09T00:00:00Z", "endDate": "2022-09-08T00:00:00Z"}`
    ok, violations, _ := validator.ValidateStringInto(obj, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"startDate": "2022-09-09T00:00:00Z", "endDate": "2022-09-09T00:00:00Z"}`
    ok, violations, _ = validator.ValidateStringInto(obj, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    obj = `{"startDate": "2022-09-08T00:00:00Z", "endDate": "2022-09-09T00:00:00Z"}`
    ok, violations, _ = validator.ValidateStringInto(obj, my)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}
```
[try on go-playground](https://go.dev/play/p/NAr3LLrwr8t)

</details>
<br>
<details>
    <summary><strong>With relative array value...</strong></summary>

```go
package main

import (
    "fmt"
    "net/http"
    "strings"
    "time"

    "github.com/marrow16/valix"
)

type DatesRequest struct {
    Dates []*time.Time `json:"dates" v8n:"type:array,&aof{Type:'datetime', Constraints:[&acond{When:'!first', Constraint:&dtgto{PropertyName:'[-1]'}}]}"`
}

var datesReqValidator = valix.MustCompileValidatorFor(DatesRequest{}, nil)

func main() {
    dates := &DatesRequest{}

    req := buildSimulatedHttpReq(`{"dates":["2022-09-01T12:00:00Z", "2022-09-02T12:00:00Z", "2022-09-03T12:00:00Z", "2022-09-03T12:00:00Z"]}`)
    ok, violations, _ := datesReqValidator.RequestValidateInto(req, dates)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq(`{"dates":["2022-09-01T12:00:00Z", "2022-09-01T12:00:00Z"]}`)
    ok, violations, _ = datesReqValidator.RequestValidateInto(req, dates)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }

    req = buildSimulatedHttpReq(`{"dates":["2022-09-01T12:00:00Z", "2022-09-02T12:00:00Z"]}`)
    ok, violations, _ = datesReqValidator.RequestValidateInto(req, dates)
    fmt.Printf("Passed? %v\n", ok)
    for i, v := range violations {
        fmt.Printf("Violation[%d] Message: %s, Property: %s, Path: %s\n", i+1, v.Message, v.Property, v.Path)
    }
}

func buildSimulatedHttpReq(body string) *http.Request {
    req, _ := http.NewRequest("POST", "example.com/test", strings.NewReader(body))
    return req
}
```
[try on go-playground](https://go.dev/play/p/nH0gKZtxYhI)

</details>
