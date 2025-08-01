# Organization

https://trello.com/docs/api/organization/index.html

```ts
const organizationController = new OrganizationController(client);
```

## Class Name

`OrganizationController`

## Methods

* [Add Organizations](../../doc/controllers/organization.md#add-organizations)
* [Delete Organizations by Id Org](../../doc/controllers/organization.md#delete-organizations-by-id-org)
* [Get Organizations by Id Org](../../doc/controllers/organization.md#get-organizations-by-id-org)
* [Update Organizations by Id Org](../../doc/controllers/organization.md#update-organizations-by-id-org)
* [Get Organizations Actions by Id Org](../../doc/controllers/organization.md#get-organizations-actions-by-id-org)
* [Get Organizations Boards by Id Org](../../doc/controllers/organization.md#get-organizations-boards-by-id-org)
* [Get Organizations Boards by Id Org by Filter](../../doc/controllers/organization.md#get-organizations-boards-by-id-org-by-filter)
* [Get Organizations Deltas by Id Org](../../doc/controllers/organization.md#get-organizations-deltas-by-id-org)
* [Update Organizations Desc by Id Org](../../doc/controllers/organization.md#update-organizations-desc-by-id-org)
* [Update Organizations Display Name by Id Org](../../doc/controllers/organization.md#update-organizations-display-name-by-id-org)
* [Delete Organizations Logo by Id Org](../../doc/controllers/organization.md#delete-organizations-logo-by-id-org)
* [Add Organizations Logo by Id Org](../../doc/controllers/organization.md#add-organizations-logo-by-id-org)
* [Get Organizations Members by Id Org](../../doc/controllers/organization.md#get-organizations-members-by-id-org)
* [Update Organizations Members by Id Org](../../doc/controllers/organization.md#update-organizations-members-by-id-org)
* [Get Organizations Members by Id Org by Filter](../../doc/controllers/organization.md#get-organizations-members-by-id-org-by-filter)
* [Delete Organizations Members by Id Org by Id Member](../../doc/controllers/organization.md#delete-organizations-members-by-id-org-by-id-member)
* [Update Organizations Members by Id Org by Id Member](../../doc/controllers/organization.md#update-organizations-members-by-id-org-by-id-member)
* [Delete Organizations Members All by Id Org by Id Member](../../doc/controllers/organization.md#delete-organizations-members-all-by-id-org-by-id-member)
* [Get Organizations Members Cards by Id Org by Id Member](../../doc/controllers/organization.md#get-organizations-members-cards-by-id-org-by-id-member)
* [Update Organizations Members Deactivated by Id Org by Id Member](../../doc/controllers/organization.md#update-organizations-members-deactivated-by-id-org-by-id-member)
* [Get Organizations Members Invited by Id Org](../../doc/controllers/organization.md#get-organizations-members-invited-by-id-org)
* [Get Organizations Members Invited by Id Org by Field](../../doc/controllers/organization.md#get-organizations-members-invited-by-id-org-by-field)
* [Get Organizations Memberships by Id Org](../../doc/controllers/organization.md#get-organizations-memberships-by-id-org)
* [Get Organizations Memberships by Id Org by Id Membership](../../doc/controllers/organization.md#get-organizations-memberships-by-id-org-by-id-membership)
* [Update Organizations Memberships by Id Org by Id Membership](../../doc/controllers/organization.md#update-organizations-memberships-by-id-org-by-id-membership)
* [Update Organizations Name by Id Org](../../doc/controllers/organization.md#update-organizations-name-by-id-org)
* [Delete Organizations Prefs Associated Domain by Id Org](../../doc/controllers/organization.md#delete-organizations-prefs-associated-domain-by-id-org)
* [Update Organizations Prefs Associated Domain by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-associated-domain-by-id-org)
* [Update Organizations Prefs Board Visibility Restrict Org by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-board-visibility-restrict-org-by-id-org)
* [Update Organizations Prefs Board Visibility Restrict Private by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-board-visibility-restrict-private-by-id-org)
* [Update Organizations Prefs Board Visibility Restrict Public by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-board-visibility-restrict-public-by-id-org)
* [Update Organizations Prefs External Members Disabled by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-external-members-disabled-by-id-org)
* [Update Organizations Prefs Google Apps Version by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-google-apps-version-by-id-org)
* [Delete Organizations Prefs Org Invite Restrict by Id Org](../../doc/controllers/organization.md#delete-organizations-prefs-org-invite-restrict-by-id-org)
* [Update Organizations Prefs Org Invite Restrict by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-org-invite-restrict-by-id-org)
* [Update Organizations Prefs Permission Level by Id Org](../../doc/controllers/organization.md#update-organizations-prefs-permission-level-by-id-org)
* [Update Organizations Website by Id Org](../../doc/controllers/organization.md#update-organizations-website-by-id-org)
* [Get Organizations by Id Org by Field](../../doc/controllers/organization.md#get-organizations-by-id-org-by-field)


# Add Organizations

```ts
async addOrganizations(
  key: string,
  token: string,
  body: Organizations,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Organizations`](../../doc/models/organizations.md) | Body, Required | Attributes of "Organizations" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const key = 'key0';

const token = 'token6';

const body: Organizations = {
};

try {
  const { result, ...httpResponse } = await organizationController.addOrganizations(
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


# Delete Organizations by Id Org

```ts
async deleteOrganizationsByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.deleteOrganizationsByIdOrg(
    idOrg,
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


# Get Organizations by Id Org

```ts
async getOrganizationsByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  actions?: string,
  actionsEntities?: string,
  actionsDisplay?: string,
  actionsLimit?: string,
  actionFields?: string,
  memberships?: string,
  membershipsMember?: string,
  membershipsMemberFields?: string,
  members?: string,
  memberFields?: string,
  memberActivity?: string,
  membersInvited?: string,
  membersInvitedFields?: string,
  boards?: string,
  boardFields?: string,
  boardActions?: string,
  boardActionsEntities?: string,
  boardActionsDisplay?: string,
  boardActionsFormat?: string,
  boardActionsSince?: string,
  boardActionsLimit?: string,
  boardActionFields?: string,
  boardLists?: string,
  paidAccount?: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `actions` | `string \| undefined` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `actionsEntities` | `string \| undefined` | Query, Optional | true or false |
| `actionsDisplay` | `string \| undefined` | Query, Optional | true or false |
| `actionsLimit` | `string \| undefined` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `'50'` |
| `actionFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `'all'` |
| `memberships` | `string \| undefined` | Query, Optional | all or a comma-separated list of: active, admin, deactivated, me or normal<br><br>**Default**: `'none'` |
| `membershipsMember` | `string \| undefined` | Query, Optional | true or false |
| `membershipsMemberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'fullName and username'` |
| `members` | `string \| undefined` | Query, Optional | One of: admins, all, none, normal or owners<br><br>**Default**: `'none'` |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, fullName, initials, username and confirmed'` |
| `memberActivity` | `string \| undefined` | Query, Optional | true or false ; works for premium organizations only. |
| `membersInvited` | `string \| undefined` | Query, Optional | One of: admins, all, none, normal or owners<br><br>**Default**: `'none'` |
| `membersInvitedFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, initials, fullName and username'` |
| `boards` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, members, open, organization, pinned, public, starred or unpinned<br><br>**Default**: `'none'` |
| `boardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'all'` |
| `boardActions` | `string \| undefined` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `boardActionsEntities` | `string \| undefined` | Query, Optional | true or false |
| `boardActionsDisplay` | `string \| undefined` | Query, Optional | true or false |
| `boardActionsFormat` | `string \| undefined` | Query, Optional | One of: count, list or minimal<br><br>**Default**: `'list'` |
| `boardActionsSince` | `string \| undefined` | Query, Optional | A date, null or lastView |
| `boardActionsLimit` | `string \| undefined` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `'50'` |
| `boardActionFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `'all'` |
| `boardLists` | `string \| undefined` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `'none'` |
| `paidAccount` | `string \| undefined` | Query, Optional | true or false |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `'name, displayName, desc, descData, url, website, logoHash, products and powerUps'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const actionsLimit = '50';

const actionFields = 'all';

const memberships = 'none';

const membershipsMemberFields = 'fullName and username';

const members = 'none';

const memberFields = 'avatarHash, fullName, initials, username and confirmed';

const membersInvited = 'none';

const membersInvitedFields = 'avatarHash, initials, fullName and username';

const boards = 'none';

const boardFields = 'all';

const boardActionsFormat = 'list';

const boardActionsLimit = '50';

const boardActionFields = 'all';

const boardLists = 'none';

const fields = 'name, displayName, desc, descData, url, website, logoHash, products and powerUps';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsByIdOrg(
    idOrg,
    key,
    token,
    undefined,
    undefined,
    undefined,
    actionsLimit,
    actionFields,
    memberships,
    undefined,
    membershipsMemberFields,
    members,
    memberFields,
    undefined,
    membersInvited,
    membersInvitedFields,
    boards,
    boardFields,
    undefined,
    undefined,
    undefined,
    boardActionsFormat,
    undefined,
    boardActionsLimit,
    boardActionFields,
    boardLists,
    undefined,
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


# Update Organizations by Id Org

```ts
async updateOrganizationsByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: Organizations,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Organizations`](../../doc/models/organizations.md) | Body, Required | Attributes of "Organizations" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: Organizations = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsByIdOrg(
    idOrg,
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


# Get Organizations Actions by Id Org

```ts
async getOrganizationsActionsByIdOrg(
  idOrg: string,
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
| `idOrg` | `string` | Template, Required | idOrg or name |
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
const idOrg = 'idOrg0';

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
  const { result, ...httpResponse } = await organizationController.getOrganizationsActionsByIdOrg(
    idOrg,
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


# Get Organizations Boards by Id Org

```ts
async getOrganizationsBoardsByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  filter?: string,
  fields?: string,
  actions?: string,
  actionsEntities?: string,
  actionsLimit?: string,
  actionsFormat?: string,
  actionsSince?: string,
  actionFields?: string,
  memberships?: string,
  organization?: string,
  organizationFields?: string,
  lists?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, members, open, organization, pinned, public, starred or unpinned<br><br>**Default**: `'all'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'all'` |
| `actions` | `string \| undefined` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `actionsEntities` | `string \| undefined` | Query, Optional | true or false |
| `actionsLimit` | `string \| undefined` | Query, Optional | a number from 0 to 1000<br><br>**Default**: `'50'` |
| `actionsFormat` | `string \| undefined` | Query, Optional | One of: count, list or minimal<br><br>**Default**: `'list'` |
| `actionsSince` | `string \| undefined` | Query, Optional | A date, null or lastView |
| `actionFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: data, date, idMemberCreator or type<br><br>**Default**: `'all'` |
| `memberships` | `string \| undefined` | Query, Optional | all or a comma-separated list of: active, admin, deactivated, me or normal<br><br>**Default**: `'none'` |
| `organization` | `string \| undefined` | Query, Optional | true or false |
| `organizationFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: billableMemberCount, desc, descData, displayName, idBoards, invitations, invited, logoHash, memberships, name, powerUps, prefs, premiumFeatures, products, url or website<br><br>**Default**: `'name and displayName'` |
| `lists` | `string \| undefined` | Query, Optional | One of: all, closed, none or open<br><br>**Default**: `'none'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const filter = 'all';

const fields = 'all';

const actionsLimit = '50';

const actionsFormat = 'list';

const actionFields = 'all';

const memberships = 'none';

const organizationFields = 'name and displayName';

const lists = 'none';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsBoardsByIdOrg(
    idOrg,
    key,
    token,
    filter,
    fields,
    undefined,
    undefined,
    actionsLimit,
    actionsFormat,
    undefined,
    actionFields,
    memberships,
    undefined,
    organizationFields,
    lists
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


# Get Organizations Boards by Id Org by Filter

:information_source: **Note** This endpoint does not require authentication.

```ts
async getOrganizationsBoardsByIdOrgByFilter(
  idOrg: string,
  filter: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const filter = 'filter4';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsBoardsByIdOrgByFilter(
    idOrg,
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


# Get Organizations Deltas by Id Org

```ts
async getOrganizationsDeltasByIdOrg(
  idOrg: string,
  tags: string,
  ixLastUpdate: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `tags` | `string` | Query, Required | A valid tag for subscribing |
| `ixLastUpdate` | `string` | Query, Required | a number from -1 to Infinity |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const tags = 'tags0';

const ixLastUpdate = 'ixLastUpdate2';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsDeltasByIdOrg(
    idOrg,
    tags,
    ixLastUpdate,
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


# Update Organizations Desc by Id Org

```ts
async updateOrganizationsDescByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: OrganizationsDesc,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsDesc`](../../doc/models/organizations-desc.md) | Body, Required | Attributes of "Organizations Desc" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: OrganizationsDesc = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsDescByIdOrg(
    idOrg,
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


# Update Organizations Display Name by Id Org

```ts
async updateOrganizationsDisplayNameByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: OrganizationsDisplayName,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsDisplayName`](../../doc/models/organizations-display-name.md) | Body, Required | Attributes of "Organizations Display Name" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: OrganizationsDisplayName = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsDisplayNameByIdOrg(
    idOrg,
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


# Delete Organizations Logo by Id Org

```ts
async deleteOrganizationsLogoByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.deleteOrganizationsLogoByIdOrg(
    idOrg,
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


# Add Organizations Logo by Id Org

```ts
async addOrganizationsLogoByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: OrganizationsLogo,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsLogo`](../../doc/models/organizations-logo.md) | Body, Required | Attributes of "Organizations Logo" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: OrganizationsLogo = {
};

try {
  const { result, ...httpResponse } = await organizationController.addOrganizationsLogoByIdOrg(
    idOrg,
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


# Get Organizations Members by Id Org

```ts
async getOrganizationsMembersByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  filter?: string,
  fields?: string,
  activity?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string \| undefined` | Query, Optional | One of: admins, all, none, normal or owners<br><br>**Default**: `'all'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'fullName and username'` |
| `activity` | `string \| undefined` | Query, Optional | true or false ; works for premium organizations only. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const filter = 'all';

const fields = 'fullName and username';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembersByIdOrg(
    idOrg,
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


# Update Organizations Members by Id Org

```ts
async updateOrganizationsMembersByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: OrganizationsMembers,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMembers`](../../doc/models/organizations-members.md) | Body, Required | Attributes of "Organizations Members" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: OrganizationsMembers = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsMembersByIdOrg(
    idOrg,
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


# Get Organizations Members by Id Org by Filter

:information_source: **Note** This endpoint does not require authentication.

```ts
async getOrganizationsMembersByIdOrgByFilter(
  idOrg: string,
  filter: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `filter` | `string` | Template, Required | filter |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const filter = 'filter4';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembersByIdOrgByFilter(
    idOrg,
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


# Delete Organizations Members by Id Org by Id Member

```ts
async deleteOrganizationsMembersByIdOrgByIdMember(
  idOrg: string,
  idMember: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMember = 'idMember6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.deleteOrganizationsMembersByIdOrgByIdMember(
    idOrg,
    idMember,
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


# Update Organizations Members by Id Org by Id Member

```ts
async updateOrganizationsMembersByIdOrgByIdMember(
  idOrg: string,
  idMember: string,
  key: string,
  token: string,
  body: OrganizationsMembers,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMembers`](../../doc/models/organizations-members.md) | Body, Required | Attributes of "Organizations Members" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMember = 'idMember6';

const key = 'key0';

const token = 'token6';

const body: OrganizationsMembers = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsMembersByIdOrgByIdMember(
    idOrg,
    idMember,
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


# Delete Organizations Members All by Id Org by Id Member

```ts
async deleteOrganizationsMembersAllByIdOrgByIdMember(
  idOrg: string,
  idMember: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMember = 'idMember6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.deleteOrganizationsMembersAllByIdOrgByIdMember(
    idOrg,
    idMember,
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


# Get Organizations Members Cards by Id Org by Id Member

```ts
async getOrganizationsMembersCardsByIdOrgByIdMember(
  idOrg: string,
  idMember: string,
  key: string,
  token: string,
  actions?: string,
  attachments?: string,
  attachmentFields?: string,
  members?: string,
  memberFields?: string,
  checkItemStates?: string,
  checklists?: string,
  board?: string,
  boardFields?: string,
  list?: string,
  listFields?: string,
  filter?: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `actions` | `string \| undefined` | Query, Optional | all or a comma-separated list of: addAttachmentToCard, addChecklistToCard, addMemberToBoard, addMemberToCard, addMemberToOrganization, addToOrganizationBoard, commentCard, convertToCardFromCheckItem, copyBoard, copyCard, copyCommentCard, createBoard, createCard, createList, createOrganization, deleteAttachmentFromCard, deleteBoardInvitation, deleteCard, deleteOrganizationInvitation, disablePowerUp, emailCard, enablePowerUp, makeAdminOfBoard, makeNormalMemberOfBoard, makeNormalMemberOfOrganization, makeObserverOfBoard, memberJoinedTrello, moveCardFromBoard, moveCardToBoard, moveListFromBoard, moveListToBoard, removeChecklistFromCard, removeFromOrganizationBoard, removeMemberFromCard, unconfirmedBoardInvitation, unconfirmedOrganizationInvitation, updateBoard, updateCard, updateCard:closed, updateCard:desc, updateCard:idList, updateCard:name, updateCheckItemStateOnCard, updateChecklist, updateList, updateList:closed, updateList:name, updateMember or updateOrganization |
| `attachments` | `string \| undefined` | Query, Optional | A boolean value or &quot;cover&quot; for only card cover attachments |
| `attachmentFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: bytes, date, edgeColor, idMember, isUpload, mimeType, name, previews or url<br><br>**Default**: `'all'` |
| `members` | `string \| undefined` | Query, Optional | true or false |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'avatarHash, fullName, initials and username'` |
| `checkItemStates` | `string \| undefined` | Query, Optional | true or false |
| `checklists` | `string \| undefined` | Query, Optional | One of: all or none<br><br>**Default**: `'none'` |
| `board` | `string \| undefined` | Query, Optional | true or false |
| `boardFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'name, desc, closed, idOrganization, pinned, url and prefs'` |
| `list` | `string \| undefined` | Query, Optional | true or false |
| `listFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, idBoard, name, pos or subscribed<br><br>**Default**: `'all'` |
| `filter` | `string \| undefined` | Query, Optional | One of: all, closed, none, open or visible<br><br>**Default**: `'visible'` |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: badges, checkItemStates, closed, dateLastActivity, desc, descData, due, email, idAttachmentCover, idBoard, idChecklists, idLabels, idList, idMembers, idMembersVoted, idShort, labels, manualCoverAttachment, name, pos, shortLink, shortUrl, subscribed or url<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMember = 'idMember6';

const key = 'key0';

const token = 'token6';

const attachmentFields = 'all';

const memberFields = 'avatarHash, fullName, initials and username';

const checklists = 'none';

const boardFields = 'name, desc, closed, idOrganization, pinned, url and prefs';

const listFields = 'all';

const filter = 'visible';

const fields = 'all';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembersCardsByIdOrgByIdMember(
    idOrg,
    idMember,
    key,
    token,
    undefined,
    undefined,
    attachmentFields,
    undefined,
    memberFields,
    undefined,
    checklists,
    undefined,
    boardFields,
    undefined,
    listFields,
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


# Update Organizations Members Deactivated by Id Org by Id Member

```ts
async updateOrganizationsMembersDeactivatedByIdOrgByIdMember(
  idOrg: string,
  idMember: string,
  key: string,
  token: string,
  body: OrganizationsMembersDeactivated,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMember` | `string` | Template, Required | idMember |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMembersDeactivated`](../../doc/models/organizations-members-deactivated.md) | Body, Required | Attributes of "Organizations Members Deactivated" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMember = 'idMember6';

const key = 'key0';

const token = 'token6';

const body: OrganizationsMembersDeactivated = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsMembersDeactivatedByIdOrgByIdMember(
    idOrg,
    idMember,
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


# Get Organizations Members Invited by Id Org

```ts
async getOrganizationsMembersInvitedByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembersInvitedByIdOrg(
    idOrg,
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


# Get Organizations Members Invited by Id Org by Field

```ts
async getOrganizationsMembersInvitedByIdOrgByField(
  idOrg: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembersInvitedByIdOrgByField(
    idOrg,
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


# Get Organizations Memberships by Id Org

```ts
async getOrganizationsMembershipsByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  filter?: string,
  member?: string,
  memberFields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `filter` | `string \| undefined` | Query, Optional | all or a comma-separated list of: active, admin, deactivated, me or normal<br><br>**Default**: `'all'` |
| `member` | `string \| undefined` | Query, Optional | true or false |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'fullName and username'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const filter = 'all';

const memberFields = 'fullName and username';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembershipsByIdOrg(
    idOrg,
    key,
    token,
    filter,
    undefined,
    memberFields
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


# Get Organizations Memberships by Id Org by Id Membership

```ts
async getOrganizationsMembershipsByIdOrgByIdMembership(
  idOrg: string,
  idMembership: string,
  key: string,
  token: string,
  member?: string,
  memberFields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMembership` | `string` | Template, Required | idMembership |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `member` | `string \| undefined` | Query, Optional | true or false |
| `memberFields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, bio, bioData, confirmed, fullName, idPremOrgsAdmin, initials, memberType, products, status, url or username<br><br>**Default**: `'fullName and username'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMembership = 'idMembership2';

const key = 'key0';

const token = 'token6';

const memberFields = 'fullName and username';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsMembershipsByIdOrgByIdMembership(
    idOrg,
    idMembership,
    key,
    token,
    undefined,
    memberFields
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


# Update Organizations Memberships by Id Org by Id Membership

```ts
async updateOrganizationsMembershipsByIdOrgByIdMembership(
  idOrg: string,
  idMembership: string,
  key: string,
  token: string,
  body: OrganizationsMemberships,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `idMembership` | `string` | Template, Required | idMembership |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsMemberships`](../../doc/models/organizations-memberships.md) | Body, Required | Attributes of "Organizations Memberships" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const idMembership = 'idMembership2';

const key = 'key0';

const token = 'token6';

const body: OrganizationsMemberships = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsMembershipsByIdOrgByIdMembership(
    idOrg,
    idMembership,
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


# Update Organizations Name by Id Org

```ts
async updateOrganizationsNameByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: OrganizationsName,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsName`](../../doc/models/organizations-name.md) | Body, Required | Attributes of "Organizations Name" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: OrganizationsName = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsNameByIdOrg(
    idOrg,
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


# Delete Organizations Prefs Associated Domain by Id Org

```ts
async deleteOrganizationsPrefsAssociatedDomainByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.deleteOrganizationsPrefsAssociatedDomainByIdOrg(
    idOrg,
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


# Update Organizations Prefs Associated Domain by Id Org

```ts
async updateOrganizationsPrefsAssociatedDomainByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsAssociatedDomain,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsAssociatedDomain`](../../doc/models/prefs-associated-domain.md) | Body, Required | Attributes of "Prefs Associated Domain" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsAssociatedDomain = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsAssociatedDomainByIdOrg(
    idOrg,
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


# Update Organizations Prefs Board Visibility Restrict Org by Id Org

```ts
async updateOrganizationsPrefsBoardVisibilityRestrictOrgByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsBoardVisibilityRestrict,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsBoardVisibilityRestrict`](../../doc/models/prefs-board-visibility-restrict.md) | Body, Required | Attributes of "Prefs Board Visibility Restrict" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsBoardVisibilityRestrict = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsBoardVisibilityRestrictOrgByIdOrg(
    idOrg,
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


# Update Organizations Prefs Board Visibility Restrict Private by Id Org

```ts
async updateOrganizationsPrefsBoardVisibilityRestrictPrivateByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsBoardVisibilityRestrict,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsBoardVisibilityRestrict`](../../doc/models/prefs-board-visibility-restrict.md) | Body, Required | Attributes of "Prefs Board Visibility Restrict" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsBoardVisibilityRestrict = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsBoardVisibilityRestrictPrivateByIdOrg(
    idOrg,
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


# Update Organizations Prefs Board Visibility Restrict Public by Id Org

```ts
async updateOrganizationsPrefsBoardVisibilityRestrictPublicByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsBoardVisibilityRestrict,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsBoardVisibilityRestrict`](../../doc/models/prefs-board-visibility-restrict.md) | Body, Required | Attributes of "Prefs Board Visibility Restrict" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsBoardVisibilityRestrict = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsBoardVisibilityRestrictPublicByIdOrg(
    idOrg,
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


# Update Organizations Prefs External Members Disabled by Id Org

```ts
async updateOrganizationsPrefsExternalMembersDisabledByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsExternalMembersDisabled,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsExternalMembersDisabled`](../../doc/models/prefs-external-members-disabled.md) | Body, Required | Attributes of "Prefs External Members Disabled" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsExternalMembersDisabled = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsExternalMembersDisabledByIdOrg(
    idOrg,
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


# Update Organizations Prefs Google Apps Version by Id Org

```ts
async updateOrganizationsPrefsGoogleAppsVersionByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsGoogleAppsVersion,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsGoogleAppsVersion`](../../doc/models/prefs-google-apps-version.md) | Body, Required | Attributes of "Prefs Google Apps Version" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsGoogleAppsVersion = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsGoogleAppsVersionByIdOrg(
    idOrg,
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


# Delete Organizations Prefs Org Invite Restrict by Id Org

```ts
async deleteOrganizationsPrefsOrgInviteRestrictByIdOrg(
  idOrg: string,
  value: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `value` | `string` | Query, Required | An email address with optional expansion tokens |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const value = 'value2';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.deleteOrganizationsPrefsOrgInviteRestrictByIdOrg(
    idOrg,
    value,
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


# Update Organizations Prefs Org Invite Restrict by Id Org

```ts
async updateOrganizationsPrefsOrgInviteRestrictByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsOrgInviteRestrict,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsOrgInviteRestrict`](../../doc/models/prefs-org-invite-restrict.md) | Body, Required | Attributes of "Prefs Org Invite Restrict" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsOrgInviteRestrict = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsOrgInviteRestrictByIdOrg(
    idOrg,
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


# Update Organizations Prefs Permission Level by Id Org

```ts
async updateOrganizationsPrefsPermissionLevelByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: PrefsPermissionLevel,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`PrefsPermissionLevel`](../../doc/models/prefs-permission-level.md) | Body, Required | Attributes of "Prefs Permission Level" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: PrefsPermissionLevel = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsPrefsPermissionLevelByIdOrg(
    idOrg,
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


# Update Organizations Website by Id Org

```ts
async updateOrganizationsWebsiteByIdOrg(
  idOrg: string,
  key: string,
  token: string,
  body: OrganizationsWebsite,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`OrganizationsWebsite`](../../doc/models/organizations-website.md) | Body, Required | Attributes of "Organizations Website" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const key = 'key0';

const token = 'token6';

const body: OrganizationsWebsite = {
};

try {
  const { result, ...httpResponse } = await organizationController.updateOrganizationsWebsiteByIdOrg(
    idOrg,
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


# Get Organizations by Id Org by Field

:information_source: **Note** This endpoint does not require authentication.

```ts
async getOrganizationsByIdOrgByField(
  idOrg: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idOrg` | `string` | Template, Required | idOrg or name |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idOrg = 'idOrg0';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await organizationController.getOrganizationsByIdOrgByField(
    idOrg,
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

