
# Members

## Structure

`Members`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `avatarSource` | `string \| undefined` | Optional | One of: gravatar, none or upload |
| `bio` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `fullName` | `string \| undefined` | Optional | A string with a length of at least 1.  Cannot begin or end with a space. |
| `initials` | `string \| undefined` | Optional | A string with a length from 1 to 4.  Cannot begin or end with a space |
| `prefsColorBlind` | `string \| undefined` | Optional | true or false |
| `prefsLocale` | `string \| undefined` | Optional | a string with a length from 0 to 255 |
| `prefsMinutesBetweenSummaries` | `string \| undefined` | Optional | -1 (disabled), 1 or 60 |
| `username` | `string \| undefined` | Optional | A string with a length of at least 3.  Only lowercase letters, underscores, and numbers are allowed.  Must be unique. |

## Example (as JSON)

```json
{
  "avatarSource": "avatarSource4",
  "bio": "bio4",
  "fullName": "fullName8",
  "initials": "initials2",
  "prefs/colorBlind": "prefs/colorBlind8"
}
```

