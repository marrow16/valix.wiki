## Constraint: `StringPresetPattern`

### Description

### Abbreviations
`strpreset`

### Fields
| Field     | Type     | Description                                                                                                                                 |
|-----------|----------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `Preset`  | string   | the preset token (which must exist in the presets registry)<br>_Note: If the specified preset token does not exist - the constraint fails!_ |
| `Message` | string   | the violation message to be used if the constraint fails.  If empty, the default message is used                                            |
| `Stop`    | bool     | when set to true, Stop prevents further validation checks on the property if this constraint fails                                          |
| `Strict`  | bool     | when set to true, fails if the value being checked is not a correct type                                                                    |

### Examples

