## Constraint: `DatetimeRange`

### Description


### Abbreviations
  `dtrange`

### Fields
| Field          | Type   | Description                                                                                                                                                   |
|----------------|--------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Minimum`      | string | is the minimum datetime/date (if this is empty, then no minimum check is performed)                                                                           |
| `Maximum`      | string | is the maximum datetime/date (if this is empty, then no maximum check is performed)                                                                           |
| `ExcTime`      | bool   | when set to true, excludes the time when comparing.<br>Note: This also excludes the effect of any timezone offsets specified in either of the compared values |
| `ExclusiveMin` | bool   | if set to true, specifies the minimum value is exclusive                                                                                                      |
| `ExclusiveMax` | bool   | if set to true, specifies the maximum value is exclusive                                                                                                      |
| `Message`      | string | the violation message to be used if the constraint fails.  If empty, the default message is used                                                              |
| `Stop`         | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails                                                            |

### Examples
