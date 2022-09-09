## Constraint: `StringValidCurrencyCode`

### Description


### Abbreviations
  `iso4217`,`iso4217-numeric`,`iso4217-alpha`,`strccy`

### Fields
| Field       | Type      | Description     |
|-------------|-----------|-----------------|
| `AllowNumeric` | | |
| `AllowHistorical` | | |
| `AllowUnofficial` | | |
| `AllowCrypto` | | |
| `AllowTestCode` | | |
| `AllowNoCode` | | |
| `NumericOnly` | | |
| `Message`     | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`        | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |
