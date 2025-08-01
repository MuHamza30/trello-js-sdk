
# Tokens Webhooks

## Structure

`TokensWebhooks`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `callbackURL` | `string \| undefined` | Optional | A valid URL that is reachable with a HEAD request |
| `description` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `idModel` | `string \| undefined` | Optional | id of the model to be monitored |

## Example (as JSON)

```json
{
  "callbackURL": "callbackURL4",
  "description": "description2",
  "idModel": "idModel2"
}
```

