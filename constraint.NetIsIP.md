[![Prev](https://img.shields.io/badge/%3cPrev-9cf)](constraint.NetIsHostname)
[![Home](https://img.shields.io/badge/Home-9cf)](Constraints-Reference)
[![Next](https://img.shields.io/badge/Next%3e-9cf)](constraint.NetIsMac)

## Constraint: `NetIsIP`

### Description


### V8n Tag Abbreviation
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
