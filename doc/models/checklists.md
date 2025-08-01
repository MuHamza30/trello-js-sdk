
# Checklists

## Structure

`Checklists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idBoard` | `string \| undefined` | Optional | id of the board that the checklist should be added to |
| `idCard` | `string \| undefined` | Optional | id of the card that the checklist should be added to |
| `idChecklistSource` | `string \| undefined` | Optional | The id of the source checklist to copy into a new checklist. |
| `name` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `pos` | `string \| undefined` | Optional | A position. top , bottom , or a positive number. |

## Example (as JSON)

```json
{
  "idBoard": "idBoard8",
  "idCard": "idCard0",
  "idChecklistSource": "idChecklistSource6",
  "name": "name4",
  "pos": "pos4"
}
```

