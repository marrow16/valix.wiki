## Constraint: `NetIsIP`

### Description


### Abbreviations
  `isIP`

### Fields
| Field       | Type      | Description     |
|-------------|-----------|-----------------|
| `V4Only` | | |
| `V6Only` | | |
| `Resolvable` | | |
| `DisallowLoopback` | | |
| `DisallowPrivate` | | |
| `AllowLocalhost` | | |
| `Message`     | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`        | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |
