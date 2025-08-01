# Checklist

https://trello.com/docs/api/checklist/index.html

```ts
const checklistController = new ChecklistController(client);
```

## Class Name

`ChecklistController`

## Methods

* [Add Checklists](../../doc/controllers/checklist.md#add-checklists)
* [Delete Checklists by Id Checklist](../../doc/controllers/checklist.md#delete-checklists-by-id-checklist)
* [Get Checklists by Id Checklist](../../doc/controllers/checklist.md#get-checklists-by-id-checklist)
* [Update Checklists by Id Checklist](../../doc/controllers/checklist.md#update-checklists-by-id-checklist)
* [Get Checklists Board by Id Checklist](../../doc/controllers/checklist.md#get-checklists-board-by-id-checklist)
* [Get Checklists Board by Id Checklist by Field](../../doc/controllers/checklist.md#get-checklists-board-by-id-checklist-by-field)
* [Get Checklists Cards by Id Checklist](../../doc/controllers/checklist.md#get-checklists-cards-by-id-checklist)
* [Get Checklists Cards by Id Checklist by Filter](../../doc/controllers/checklist.md#get-checklists-cards-by-id-checklist-by-filter)
* [Get Checklists Check Items by Id Checklist](../../doc/controllers/checklist.md#get-checklists-check-items-by-id-checklist)
* [Add Checklists Check Items by Id Checklist](../../doc/controllers/checklist.md#add-checklists-check-items-by-id-checklist)
* [Delete Checklists Check Items by Id Checklist by Id Check Item](../../doc/controllers/checklist.md#delete-checklists-check-items-by-id-checklist-by-id-check-item)
* [Get Checklists Check Items by Id Checklist by Id Check Item](../../doc/controllers/checklist.md#get-checklists-check-items-by-id-checklist-by-id-check-item)
* [Update Checklists Id Card by Id Checklist](../../doc/controllers/checklist.md#update-checklists-id-card-by-id-checklist)
* [Update Checklists Name by Id Checklist](../../doc/controllers/checklist.md#update-checklists-name-by-id-checklist)
* [Update Checklists Pos by Id Checklist](../../doc/controllers/checklist.md#update-checklists-pos-by-id-checklist)
* [Get Checklists by Id Checklist by Field](../../doc/controllers/checklist.md#get-checklists-by-id-checklist-by-field)


# Add Checklists

```ts
async addChecklists(
  key: string,
  token: string,
  body: Checklists,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Checklists`](../../doc/models/checklists.md) | Body, Required | Attributes of "Checklists" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const key = 'key0';

const token = 'token6';

const body: Checklists = {
};

try {
  const { result, ...httpResponse } = await checklistController.addChecklists(
    key,
    token,
    body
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


# Delete Checklists by Id Checklist

```ts
async deleteChecklistsByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await checklistController.deleteChecklistsByIdChecklist(
    idChecklist,
    key,
    token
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


# Get Checklists by Id Checklist

```ts
async getChecklistsByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  cards?: string,
  cardFields?: string,
  checkItems?: string,
  checkItemFields?: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `cards` | `string \| undefined` | Query, Optional | One of: all, closed, none, open or visible<br><br>**Default**: `'none'` |
| `cardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `'all'` |
| `checkItems` | `string \| undefined` | Query, Optional | One of: all or none<br><br>**Default**: `'all'` |
| `checkItemFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: name, nameData, pos, state or type<br><br>**Default**: `'name, nameData, pos and state'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: idBoard, idCard, name or pos<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const cards = 'none';

const cardFields = 'all';

const checkItems = 'all';

const checkItemFields = 'name, nameData, pos and state';

const fields = 'all';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsByIdChecklist(
    idChecklist,
    key,
    token,
    cards,
    cardFields,
    checkItems,
    checkItemFields,
    fields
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


# Update Checklists by Id Checklist

```ts
async updateChecklistsByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  body: Checklists,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Checklists`](../../doc/models/checklists.md) | Body, Required | Attributes of "Checklists" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const body: Checklists = {
};

try {
  const { result, ...httpResponse } = await checklistController.updateChecklistsByIdChecklist(
    idChecklist,
    key,
    token,
    body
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


# Get Checklists Board by Id Checklist

```ts
async getChecklistsBoardByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsBoardByIdChecklist(
    idChecklist,
    key,
    token,
    fields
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


# Get Checklists Board by Id Checklist by Field

```ts
async getChecklistsBoardByIdChecklistByField(
  idChecklist: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsBoardByIdChecklistByField(
    idChecklist,
    field,
    key,
    token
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


# Get Checklists Cards by Id Checklist

```ts
async getChecklistsCardsByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  actions?: string,
  attachments?: string,
  attachmentFields?: string,
  stickers?: string,
  members?: string,
  memberFields?: string,
  checkItemStates?: string,
  checklists?: string,
  limit?: string,
  since?: string,
  before?: string,
  filter?: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `actions` | `string \| undefined` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `attachments` | `string \| undefined` | Query, Optional | A boolean value or &quot;cover&quot; for only card cover attachments |
| `attachmentFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: bytes, date, edgeColor, idMember, isUpload, mimeType, name, previews or url<br><br>**Default**: `'all'` |
| `stickers` | `string \| undefined` | Query, Optional | true or false |
| `members` | `string \| undefined` | Query, Optional | true or false |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, fullName, initials and username'` |
| `checkItemStates` | `string \| undefined` | Query, Optional | true or false |
| `checklists` | `string \| undefined` | Query, Optional | One of: all or none<br><br>**Default**: `'none'` |
| `limit` | `string \| undefined` | Query, Optional | a number from 1 to 1000 |
| `since` | `string \| undefined` | Query, Optional | A date, or null |
| `before` | `string \| undefined` | Query, Optional | A date, or null |
| `filter` | `string \| undefined` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `'open'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const attachmentFields = 'all';

const memberFields = 'avatarHash, fullName, initials and username';

const checklists = 'none';

const filter = 'open';

const fields = 'all';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsCardsByIdChecklist(
    idChecklist,
    key,
    token,
    undefined,
    undefined,
    attachmentFields,
    undefined,
    undefined,
    memberFields,
    undefined,
    checklists,
    undefined,
    undefined,
    undefined,
    filter,
    fields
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


# Get Checklists Cards by Id Checklist by Filter

:information_source: **Note** This endpoint does not require authentication.

```ts
async getChecklistsCardsByIdChecklistByFilter(
  idChecklist: string,
  filter: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const filter = 'filter4';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsCardsByIdChecklistByFilter(
    idChecklist,
    filter,
    key,
    token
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


# Get Checklists Check Items by Id Checklist

```ts
async getChecklistsCheckItemsByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  filter?: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string \| undefined` | Query, Optional | One of: all or none<br><br>**Default**: `'all'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: name, nameData, pos, state or type<br><br>**Default**: `'name, nameData, pos and state'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const filter = 'all';

const fields = 'name, nameData, pos and state';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsCheckItemsByIdChecklist(
    idChecklist,
    key,
    token,
    filter,
    fields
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


# Add Checklists Check Items by Id Checklist

```ts
async addChecklistsCheckItemsByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  body: ChecklistsCheckItems,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsCheckItems`](../../doc/models/checklists-check-items.md) | Body, Required | Attributes of "Checklists Check Items" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const body: ChecklistsCheckItems = {
};

try {
  const { result, ...httpResponse } = await checklistController.addChecklistsCheckItemsByIdChecklist(
    idChecklist,
    key,
    token,
    body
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


# Delete Checklists Check Items by Id Checklist by Id Check Item

```ts
async deleteChecklistsCheckItemsByIdChecklistByIdCheckItem(
  idChecklist: string,
  idCheckItem: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `idCheckItem` | `string` | Template, Required | idCheckItem |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const idCheckItem = 'idCheckItem8';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await checklistController.deleteChecklistsCheckItemsByIdChecklistByIdCheckItem(
    idChecklist,
    idCheckItem,
    key,
    token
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


# Get Checklists Check Items by Id Checklist by Id Check Item

```ts
async getChecklistsCheckItemsByIdChecklistByIdCheckItem(
  idChecklist: string,
  idCheckItem: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `idCheckItem` | `string` | Template, Required | idCheckItem |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: name, nameData, pos, state or type<br><br>**Default**: `'name, nameData, pos and state'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const idCheckItem = 'idCheckItem8';

const key = 'key0';

const token = 'token6';

const fields = 'name, nameData, pos and state';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsCheckItemsByIdChecklistByIdCheckItem(
    idChecklist,
    idCheckItem,
    key,
    token,
    fields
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


# Update Checklists Id Card by Id Checklist

```ts
async updateChecklistsIdCardByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  body: ChecklistsIdCard,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsIdCard`](../../doc/models/checklists-id-card.md) | Body, Required | Attributes of "Checklists Id Card" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const body: ChecklistsIdCard = {
};

try {
  const { result, ...httpResponse } = await checklistController.updateChecklistsIdCardByIdChecklist(
    idChecklist,
    key,
    token,
    body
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


# Update Checklists Name by Id Checklist

```ts
async updateChecklistsNameByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  body: ChecklistsName,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsName`](../../doc/models/checklists-name.md) | Body, Required | Attributes of "Checklists Name" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const body: ChecklistsName = {
};

try {
  const { result, ...httpResponse } = await checklistController.updateChecklistsNameByIdChecklist(
    idChecklist,
    key,
    token,
    body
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


# Update Checklists Pos by Id Checklist

```ts
async updateChecklistsPosByIdChecklist(
  idChecklist: string,
  key: string,
  token: string,
  body: ChecklistsPos,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ChecklistsPos`](../../doc/models/checklists-pos.md) | Body, Required | Attributes of "Checklists Pos" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const key = 'key0';

const token = 'token6';

const body: ChecklistsPos = {
};

try {
  const { result, ...httpResponse } = await checklistController.updateChecklistsPosByIdChecklist(
    idChecklist,
    key,
    token,
    body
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


# Get Checklists by Id Checklist by Field

:information_source: **Note** This endpoint does not require authentication.

```ts
async getChecklistsByIdChecklistByField(
  idChecklist: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idChecklist` | `string` | Template, Required | idChecklist |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idChecklist = 'idChecklist6';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await checklistController.getChecklistsByIdChecklistByField(
    idChecklist,
    field,
    key,
    token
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

