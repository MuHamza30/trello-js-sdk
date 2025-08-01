# Search

https://trello.com/docs/api/search/index.html

```ts
const searchController = new SearchController(client);
```

## Class Name

`SearchController`

## Methods

* [Get Search](../../doc/controllers/search.md#get-search)
* [Get Search Members](../../doc/controllers/search.md#get-search-members)


# Get Search

:information_source: **Note** This endpoint does not require authentication.

```ts
async getSearch(
  query: string,
  idOrganizations: string,
  key: string,
  token: string,
  idBoards?: string,
  idCards?: string,
  modelTypes?: string,
  boardFields?: string,
  boardsLimit?: string,
  cardFields?: string,
  cardsLimit?: string,
  cardsPage?: string,
  cardBoard?: string,
  cardList?: string,
  cardMembers?: string,
  cardStickers?: string,
  cardAttachments?: string,
  organizationFields?: string,
  organizationsLimit?: string,
  memberFields?: string,
  membersLimit?: string,
  partial?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `string` | Query, Required | a string with a length from 1 to 16384 |
| `idOrganizations` | `string` | Query, Required | A comma-separated list of objectIds, 24-character hex strings |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `idBoards` | `string \| undefined` | Query, Optional | A comma-separated list of objectIds, 24-character hex strings<br><br>**Default**: `'mine'` |
| `idCards` | `string \| undefined` | Query, Optional | A comma-separated list of objectIds, 24-character hex strings |
| `modelTypes` | `string \| undefined` | Query, Optional | all or a comma-separated list of: actions, boards, cards, members or organizations<br><br>**Default**: `'all'` |
| `boardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'name and idOrganization'` |
| `boardsLimit` | `string \| undefined` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `'10'` |
| `cardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `'all'` |
| `cardsLimit` | `string \| undefined` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `'10'` |
| `cardsPage` | `string \| undefined` | Query, Optional | a number from 0 to 100<br><br>**Default**: `'0'` |
| `cardBoard` | `string \| undefined` | Query, Optional | true or false |
| `cardList` | `string \| undefined` | Query, Optional | true or false |
| `cardMembers` | `string \| undefined` | Query, Optional | true or false |
| `cardStickers` | `string \| undefined` | Query, Optional | true or false |
| `cardAttachments` | `string \| undefined` | Query, Optional | A boolean value or &quot;cover&quot; for only card cover attachments |
| `organizationFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `'name and displayName'` |
| `organizationsLimit` | `string \| undefined` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `'10'` |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, fullName, initials, username and confirmed'` |
| `membersLimit` | `string \| undefined` | Query, Optional | a number from 1 to 1000<br><br>**Default**: `'10'` |
| `partial` | `string \| undefined` | Query, Optional | true or false |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const query = 'query0';

const idOrganizations = 'idOrganizations4';

const key = 'key0';

const token = 'token6';

const idBoards = 'mine';

const modelTypes = 'all';

const boardFields = 'name and idOrganization';

const boardsLimit = '10';

const cardFields = 'all';

const cardsLimit = '10';

const cardsPage = '0';

const organizationFields = 'name and displayName';

const organizationsLimit = '10';

const memberFields = 'avatarHash, fullName, initials, username and confirmed';

const membersLimit = '10';

try {
  const { result, ...httpResponse } = await searchController.getSearch(
    query,
    idOrganizations,
    key,
    token,
    idBoards,
    undefined,
    modelTypes,
    boardFields,
    boardsLimit,
    cardFields,
    cardsLimit,
    cardsPage,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    organizationFields,
    organizationsLimit,
    memberFields,
    membersLimit
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiError` |


# Get Search Members

:information_source: **Note** This endpoint does not require authentication.

```ts
async getSearchMembers(
  query: string,
  key: string,
  token: string,
  limit?: string,
  idBoard?: string,
  idOrganization?: string,
  onlyOrgMembers?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `query` | `string` | Query, Required | a string with a length from 1 to 16384 |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `limit` | `string \| undefined` | Query, Optional | a number from 1 to 20<br><br>**Default**: `'8'` |
| `idBoard` | `string \| undefined` | Query, Optional | An id, or null |
| `idOrganization` | `string \| undefined` | Query, Optional | An id, or null |
| `onlyOrgMembers` | `string \| undefined` | Query, Optional | A boolean |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const query = 'query0';

const key = 'key0';

const token = 'token6';

const limit = '8';

try {
  const { result, ...httpResponse } = await searchController.getSearchMembers(
    query,
    key,
    token,
    limit
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Server rejection | `ApiError` |

