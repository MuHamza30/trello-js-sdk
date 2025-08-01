# List

https://trello.com/docs/api/list/index.html

```ts
const listController = new ListController(client);
```

## Class Name

`ListController`

## Methods

* [Add Lists](../../doc/controllers/list.md#add-lists)
* [Get Lists by Id List](../../doc/controllers/list.md#get-lists-by-id-list)
* [Update Lists by Id List](../../doc/controllers/list.md#update-lists-by-id-list)
* [Get Lists Actions by Id List](../../doc/controllers/list.md#get-lists-actions-by-id-list)
* [Add Lists Archive All Cards by Id List](../../doc/controllers/list.md#add-lists-archive-all-cards-by-id-list)
* [Get Lists Board by Id List](../../doc/controllers/list.md#get-lists-board-by-id-list)
* [Get Lists Board by Id List by Field](../../doc/controllers/list.md#get-lists-board-by-id-list-by-field)
* [Get Lists Cards by Id List](../../doc/controllers/list.md#get-lists-cards-by-id-list)
* [Add Lists Cards by Id List](../../doc/controllers/list.md#add-lists-cards-by-id-list)
* [Get Lists Cards by Id List by Filter](../../doc/controllers/list.md#get-lists-cards-by-id-list-by-filter)
* [Update Lists Closed by Id List](../../doc/controllers/list.md#update-lists-closed-by-id-list)
* [Update Lists Id Board by Id List](../../doc/controllers/list.md#update-lists-id-board-by-id-list)
* [Add Lists Move All Cards by Id List](../../doc/controllers/list.md#add-lists-move-all-cards-by-id-list)
* [Update Lists Name by Id List](../../doc/controllers/list.md#update-lists-name-by-id-list)
* [Update Lists Pos by Id List](../../doc/controllers/list.md#update-lists-pos-by-id-list)
* [Update Lists Subscribed by Id List](../../doc/controllers/list.md#update-lists-subscribed-by-id-list)
* [Get Lists by Id List by Field](../../doc/controllers/list.md#get-lists-by-id-list-by-field)


# Add Lists

```ts
async addLists(
  key: string,
  token: string,
  body: Lists,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Lists`](../../doc/models/lists.md) | Body, Required | Attributes of "Lists" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const key = 'key0';

const token = 'token6';

const body: Lists = {
};

try {
  const { result, ...httpResponse } = await listController.addLists(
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


# Get Lists by Id List

```ts
async getListsByIdList(
  idList: string,
  key: string,
  token: string,
  cards?: string,
  cardFields?: string,
  board?: string,
  boardFields?: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `cards` | `string \| undefined` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `'none'` |
| `cardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `'all'` |
| `board` | `string \| undefined` | Query, Optional | true or false |
| `boardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'name, desc, descData, closed, idOrganization, pinned, url and prefs'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, idBoard, name, pos or subscribed<br><br>**Default**: `'name, closed, idBoard and pos'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const cards = 'none';

const cardFields = 'all';

const boardFields = 'name, desc, descData, closed, idOrganization, pinned, url and prefs';

const fields = 'name, closed, idBoard and pos';

try {
  const { result, ...httpResponse } = await listController.getListsByIdList(
    idList,
    key,
    token,
    cards,
    cardFields,
    undefined,
    boardFields,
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


# Update Lists by Id List

```ts
async updateListsByIdList(
  idList: string,
  key: string,
  token: string,
  body: Lists,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Lists`](../../doc/models/lists.md) | Body, Required | Attributes of "Lists" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: Lists = {
};

try {
  const { result, ...httpResponse } = await listController.updateListsByIdList(
    idList,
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


# Get Lists Actions by Id List

```ts
async getListsActionsByIdList(
  idList: string,
  key: string,
  token: string,
  entities?: string,
  display?: string,
  filter?: string,
  fields?: string,
  limit?: string,
  format?: string,
  since?: string,
  before?: string,
  page?: string,
  idModels?: string,
  member?: string,
  memberFields?: string,
  memberCreator?: string,
  memberCreatorFields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `entities` | `string \| undefined` | Query, Optional | true or false |
| `display` | `string \| undefined` | Query, Optional | true or false |
| `filter` | `string \| undefined` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization<br><br>**Default**: `'all'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `'all'` |
| `limit` | `string \| undefined` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `'50'` |
| `format` | `string \| undefined` | Query, Optional | One of: count, list or minimal<br><br>**Default**: `'list'` |
| `since` | `string \| undefined` | Query, Optional | A date, null or lastView |
| `before` | `string \| undefined` | Query, Optional | A date, or null |
| `page` | `string \| undefined` | Query, Optional | Page * limit must be less than 1000<br><br>**Default**: `'0'` |
| `idModels` | `string \| undefined` | Query, Optional | Only return actions related to these model ids |
| `member` | `string \| undefined` | Query, Optional | true or false |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, fullName, initials and username'` |
| `memberCreator` | `string \| undefined` | Query, Optional | true or false |
| `memberCreatorFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, fullName, initials and username'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const filter = 'all';

const fields = 'all';

const limit = '50';

const format = 'list';

const page = '0';

const memberFields = 'avatarHash, fullName, initials and username';

const memberCreatorFields = 'avatarHash, fullName, initials and username';

try {
  const { result, ...httpResponse } = await listController.getListsActionsByIdList(
    idList,
    key,
    token,
    undefined,
    undefined,
    filter,
    fields,
    limit,
    format,
    undefined,
    undefined,
    page,
    undefined,
    undefined,
    memberFields,
    undefined,
    memberCreatorFields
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


# Add Lists Archive All Cards by Id List

```ts
async addListsArchiveAllCardsByIdList(
  idList: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await listController.addListsArchiveAllCardsByIdList(
    idList,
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


# Get Lists Board by Id List

```ts
async getListsBoardByIdList(
  idList: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await listController.getListsBoardByIdList(
    idList,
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


# Get Lists Board by Id List by Field

```ts
async getListsBoardByIdListByField(
  idList: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await listController.getListsBoardByIdListByField(
    idList,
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


# Get Lists Cards by Id List

```ts
async getListsCardsByIdList(
  idList: string,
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
| `idList` | `string` | Template, Required | idList |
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
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const attachmentFields = 'all';

const memberFields = 'avatarHash, fullName, initials and username';

const checklists = 'none';

const filter = 'open';

const fields = 'all';

try {
  const { result, ...httpResponse } = await listController.getListsCardsByIdList(
    idList,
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


# Add Lists Cards by Id List

```ts
async addListsCardsByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsCards,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsCards`](../../doc/models/lists-cards.md) | Body, Required | Attributes of "Lists Cards" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsCards = {
};

try {
  const { result, ...httpResponse } = await listController.addListsCardsByIdList(
    idList,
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


# Get Lists Cards by Id List by Filter

:information_source: **Note** This endpoint does not require authentication.

```ts
async getListsCardsByIdListByFilter(
  idList: string,
  filter: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const filter = 'filter4';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await listController.getListsCardsByIdListByFilter(
    idList,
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


# Update Lists Closed by Id List

```ts
async updateListsClosedByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsClosed,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsClosed`](../../doc/models/lists-closed.md) | Body, Required | Attributes of "Lists Closed" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsClosed = {
};

try {
  const { result, ...httpResponse } = await listController.updateListsClosedByIdList(
    idList,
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


# Update Lists Id Board by Id List

```ts
async updateListsIdBoardByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsIdBoard,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsIdBoard`](../../doc/models/lists-id-board.md) | Body, Required | Attributes of "Lists Id Board" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsIdBoard = {
};

try {
  const { result, ...httpResponse } = await listController.updateListsIdBoardByIdList(
    idList,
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


# Add Lists Move All Cards by Id List

```ts
async addListsMoveAllCardsByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsMoveAllCards,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsMoveAllCards`](../../doc/models/lists-move-all-cards.md) | Body, Required | Attributes of "Lists Move All Cards" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsMoveAllCards = {
};

try {
  const { result, ...httpResponse } = await listController.addListsMoveAllCardsByIdList(
    idList,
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


# Update Lists Name by Id List

```ts
async updateListsNameByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsName,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsName`](../../doc/models/lists-name.md) | Body, Required | Attributes of "Lists Name" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsName = {
};

try {
  const { result, ...httpResponse } = await listController.updateListsNameByIdList(
    idList,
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


# Update Lists Pos by Id List

```ts
async updateListsPosByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsPos,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsPos`](../../doc/models/lists-pos.md) | Body, Required | Attributes of "Lists Pos" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsPos = {
};

try {
  const { result, ...httpResponse } = await listController.updateListsPosByIdList(
    idList,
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


# Update Lists Subscribed by Id List

```ts
async updateListsSubscribedByIdList(
  idList: string,
  key: string,
  token: string,
  body: ListsSubscribed,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`ListsSubscribed`](../../doc/models/lists-subscribed.md) | Body, Required | Attributes of "Lists Subscribed" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const key = 'key0';

const token = 'token6';

const body: ListsSubscribed = {
};

try {
  const { result, ...httpResponse } = await listController.updateListsSubscribedByIdList(
    idList,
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


# Get Lists by Id List by Field

:information_source: **Note** This endpoint does not require authentication.

```ts
async getListsByIdListByField(
  idList: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idList` | `string` | Template, Required | idList |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idList = 'idList4';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await listController.getListsByIdListByField(
    idList,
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

