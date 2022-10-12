## Constraint: `StringExactLength`

### Description
Check that a string has an exact length

_Note: By default, this constraint is non-strict - if the value being checked is not a string, this constraint does not fail (unless the `Strict` field is set)_

### Abbreviations
  `strxlen`

### Fields
| Field        | Type   | Description                                                                                        |
|--------------|--------|----------------------------------------------------------------------------------------------------|
| `Value`      | int    | the exact length expected                                                                          |
| `UseRuneLen` | bool   | if set to true, uses the rune length (true Unicode length) to check length of string               |
| `Message`    | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`       | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |
| `Strict`     | bool   | when set to true, fails if the value being checked is not a correct type                           |

### Examples
