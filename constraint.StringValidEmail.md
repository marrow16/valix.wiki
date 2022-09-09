## Constraint: `StringValidEmail`

### Description


### Abbreviations
  `stremail`

### Fields
| Field       | Type      | Description     |
|-------------|-----------|-----------------|
| `DisallowRFC5322` | | |
| `AllowIPAddress` | | |
| `AllowIPV6` | | |
| `AllowLocal` | | |
| `AllowTldOnly` | | |
| `AllowGeographicTlds` | | |
| `AllowGenericTlds` | | |
| `AllowBrandTlds` | | |
| `AllowInfraTlds` | | |
| `AllowTestTlds` | | |
| `AddCountryCodeTlds` | | |
| `ExcCountryCodeTlds` | | |
| `AddGenericTlds` | | |
| `ExcGenericTlds` | | |
| `AddBrandTlds` | | |
| `ExcBrandTlds` | | |
| `AddLocalTlds` | | |
| `ExcLocalTlds` | | |
| `Message`     | string | the violation message to be used if the constraint fails.  If empty, the default message is used   |
| `Stop`        | bool   | when set to true, Stop prevents further validation checks on the property if this constraint fails |
