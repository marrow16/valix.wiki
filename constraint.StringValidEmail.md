[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.StringValidCurrencyCode)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.StringValidISODate)

## Constraint: `StringValidEmail`

### Description


### V8n Tag Abbreviation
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
