
# Webhooks

## Structure

`Webhooks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `active` | `string \| undefined` | Optional | true or false |
| `callbackURL` | `string \| undefined` | Optional | A valid URL that is reachable with a HEAD request |
| `description` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `idModel` | `string \| undefined` | Optional | id of the model that should be hooked |

## Example (as JSON)

```json
{
  "active": "active6",
  "callbackURL": "callbackURL8",
  "description": "description4",
  "idModel": "idModel6"
}
```

