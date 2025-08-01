
# Organizations

## Structure

`Organizations`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `desc` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `displayName` | `string \| undefined` | Optional | A string with a length of at least 1.  Cannot begin or end with a space. |
| `name` | `string \| undefined` | Optional | a string with a length from 0 to 16384 |
| `prefsAssociatedDomain` | `string \| undefined` | Optional | The google apps domain to link this org to. |
| `prefsBoardVisibilityRestrictOrg` | `string \| undefined` | Optional | One of: admin, none or org |
| `prefsBoardVisibilityRestrictPrivate` | `string \| undefined` | Optional | One of: admin, none or org |
| `prefsBoardVisibilityRestrictPublic` | `string \| undefined` | Optional | One of: admin, none or org |
| `prefsExternalMembersDisabled` | `string \| undefined` | Optional | true or false |
| `prefsGoogleAppsVersion` | `string \| undefined` | Optional | a number from 1 to 2 |
| `prefsOrgInviteRestrict` | `string \| undefined` | Optional | An email address with optional expansion tokens |
| `prefsPermissionLevel` | `string \| undefined` | Optional | One of: private or public |
| `website` | `string \| undefined` | Optional | A URL starting with http:// or https:// or null |

## Example (as JSON)

```json
{
  "desc": "desc2",
  "displayName": "displayName8",
  "name": "name0",
  "prefs/associatedDomain": "prefs/associatedDomain4",
  "prefs/boardVisibilityRestrict/org": "prefs/boardVisibilityRestrict/org0"
}
```

