## Constraint: `NetIsCIDR`

### Description


### Abbreviations
  `isCIDR`

### Fields
| Field       | Type      | Description     |
|-------------|-----------|-----------------|
| `V4Only` | | |
| `V6Only` | | |
| `DisallowLoopback` | | |
| `DisallowPrivate` | | |
| `Message`     | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`        | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |
