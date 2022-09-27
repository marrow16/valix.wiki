## Constraint: `DatetimeYearsOld`

### Description


### Abbreviations
  `age`

### Fields
| Field           | Type   | Description                                                                                                                                                                                                                                         |
|-----------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Minimum`       | int    | is the minimum age (not checked if this value is zero or less)                                                                                                                                                                                      |
| `Maximum`       | int    | is the maximum age (not checked if this value is zero or less)                                                                                                                                                                                      |
| `ExclusiveMin`  | bool   | if set to true, specifies the minimum value is exclusive                                                                                                                                                                                            |
| `ExclusiveMax`  | bool   | if set to true, specifies the maximum value is exclusive                                                                                                                                                                                            |
| `ThisYear`      | bool   | if set to true, only checks the minimum/maximum age against the current year - i.e. the current age is calculated based on 23:59:59.999999999 at 31st December of the current year                                                                  |
| `ThresholdDate` | string | is an optional string representing a threshold date at which the age is calculated<br>If this is specified, the year part is ignored (the current year is always used)<br>Note: if specified, this also overrides the `ThisYear` flag               |
| `LeapdayAdjust` | bool   | if set, adjusts the way leapday birthdays are age calculated<br>By default, leapday birthdays are taken as 1st March when the current year is not a leap year<br>Setting `LeapdayAdjust` to true means that leapday birthdays are taken as 28th Feb |
| `Message`       | string | the violation message to be used if the constraint fails.  If empty, the default message is used                                                                                                                                                    |
| `Stop`          | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails                                                                                                                                                  |

### Examples
