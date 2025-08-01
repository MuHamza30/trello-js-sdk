
# Boards

## Structure

`Boards`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `closed` | `string \| undefined` | Optional | true or false |
| `desc` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `idBoardSource` | `string \| undefined` | Optional | The id of the board to copy into the new board |
| `idOrganization` | `string \| undefined` | Optional | The id or name of the organization to add the board to. |
| `keepFromSource` | `string \| undefined` | Optional | Components of the source board to copy. |
| `labelNamesBlue` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `labelNamesGreen` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `labelNamesOrange` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `labelNamesPurple` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `labelNamesRed` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `labelNamesYellow` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `name` | `string \| undefined` | Optional | a string with a length from 1 to 16384 |
| `powerUps` | `string \| undefined` | Optional | all or a comma-separated list of: calendar, cardAging, recap or voting |
| `prefsBackground` | `string \| undefined` | Optional | A standard background name, or the id of a custom background |
| `prefsCalendarFeedEnabled` | `string \| undefined` | Optional | true or false |
| `prefsCardAging` | `string \| undefined` | Optional | One of: pirate or regular |
| `prefsCardCovers` | `string \| undefined` | Optional | true or false |
| `prefsComments` | `string \| undefined` | Optional | One of: disabled, members, observers, org or public |
| `prefsInvitations` | `string \| undefined` | Optional | One of: admins or members |
| `prefsPermissionLevel` | `string \| undefined` | Optional | One of: org, private or public |
| `prefsSelfJoin` | `string \| undefined` | Optional | true or false |
| `prefsVoting` | `string \| undefined` | Optional | One of: disabled, members, observers, org or public |
| `subscribed` | `string \| undefined` | Optional | true or false |

## Example (as JSON)

```json
{
  "closed": "closed2",
  "desc": "desc2",
  "idBoardSource": "idBoardSource2",
  "idOrganization": "idOrganization8",
  "keepFromSource": "keepFromSource6"
}
```

