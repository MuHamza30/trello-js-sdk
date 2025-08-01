
# Cards

## Structure

`Cards`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `closed` | `string \| undefined` | Optional | true or false |
| `desc` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `due` | `string \| undefined` | Optional | A date, or null |
| `fileSource` | `string \| undefined` | Optional | A file |
| `idAttachmentCover` | `string \| undefined` | Optional | Id of the image attachment of this card to use as its cover, or null for no cover |
| `idBoard` | `string \| undefined` | Optional | id of the board the card should be moved to |
| `idCardSource` | `string \| undefined` | Optional | The id of the card to copy into a new card. |
| `idLabels` | `string \| undefined` | Optional | A comma-separated list of objectIds, 24-character hex strings |
| `idList` | `string \| undefined` | Optional | id of the list that the card should be added to |
| `idMembers` | `string \| undefined` | Optional | A comma-separated list of objectIds, 24-character hex strings |
| `keepFromSource` | `string \| undefined` | Optional | Properties of the card to copy over from the source. |
| `labels` | `string \| undefined` | Optional | all or a comma-separated list of: blue, green, orange, purple, red or yellow |
| `name` | `string \| undefined` | Optional | The name of the new card.  It isn&#39;t required if the name is being copied from provided by a URL, file or card that is being copied. |
| `pos` | `string \| undefined` | Optional | A position. top , bottom , or a positive number. |
| `subscribed` | `string \| undefined` | Optional | true or false |
| `urlSource` | `string \| undefined` | Optional | A URL starting with http:// or https:// or null |

## Example (as JSON)

```json
{
  "closed": "closed4",
  "desc": "desc0",
  "due": "due6",
  "fileSource": "fileSource8",
  "idAttachmentCover": "idAttachmentCover0"
}
```

