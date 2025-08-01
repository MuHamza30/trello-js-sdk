# Token

https://trello.com/docs/api/token/index.html

```ts
const tokenController = new TokenController(client);
```

## Class Name

`TokenController`

## Methods

* [Delete Tokens by Token](../../doc/controllers/token.md#delete-tokens-by-token)
* [Get Tokens by Token](../../doc/controllers/token.md#get-tokens-by-token)
* [Get Tokens Member by Token](../../doc/controllers/token.md#get-tokens-member-by-token)
* [Get Tokens Member by Token by Field](../../doc/controllers/token.md#get-tokens-member-by-token-by-field)
* [Get Tokens Webhooks by Token](../../doc/controllers/token.md#get-tokens-webhooks-by-token)
* [Add Tokens Webhooks by Token](../../doc/controllers/token.md#add-tokens-webhooks-by-token)
* [Update Tokens Webhooks by Token](../../doc/controllers/token.md#update-tokens-webhooks-by-token)
* [Delete Tokens Webhooks by Token by Id Webhook](../../doc/controllers/token.md#delete-tokens-webhooks-by-token-by-id-webhook)
* [Get Tokens Webhooks by Token by Id Webhook](../../doc/controllers/token.md#get-tokens-webhooks-by-token-by-id-webhook)
* [Get Tokens by Token by Field](../../doc/controllers/token.md#get-tokens-by-token-by-field)


# Delete Tokens by Token

```ts
async deleteTokensByToken(
  tokenTemplate: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await tokenController.deleteTokensByToken(
    tokenTemplate,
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


# Get Tokens by Token

```ts
async getTokensByToken(
  tokenTemplate: string,
  key: string,
  token: string,
  fields?: string,
  webhooks?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: dateCreated, dateExpires, idMember, identifier or permissions<br><br>**Default**: `'all'` |
| `webhooks` | `string \| undefined` | Query, Optional | true or false |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await tokenController.getTokensByToken(
    tokenTemplate,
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


# Get Tokens Member by Token

```ts
async getTokensMemberByToken(
  tokenTemplate: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: avatarHash, avatarSource, bio, bioData, confirmed, email, fullName, gravatarHash, idBoards, idBoardsPinned, idOrganizations, idPremOrgsAdmin, initials, loginTypes, memberType, oneTimeMessagesDismissed, prefs, premiumFeatures, products, status, status, trophies, uploadedAvatarHash, url or username<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await tokenController.getTokensMemberByToken(
    tokenTemplate,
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


# Get Tokens Member by Token by Field

```ts
async getTokensMemberByTokenByField(
  tokenTemplate: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await tokenController.getTokensMemberByTokenByField(
    tokenTemplate,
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


# Get Tokens Webhooks by Token

```ts
async getTokensWebhooksByToken(
  tokenTemplate: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await tokenController.getTokensWebhooksByToken(
    tokenTemplate,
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


# Add Tokens Webhooks by Token

```ts
async addTokensWebhooksByToken(
  tokenTemplate: string,
  key: string,
  token: string,
  body: TokensWebhooks,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`TokensWebhooks`](../../doc/models/tokens-webhooks.md) | Body, Required | Attributes of "Tokens Webhooks" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const key = 'key0';

const token = 'token6';

const body: TokensWebhooks = {
};

try {
  const { result, ...httpResponse } = await tokenController.addTokensWebhooksByToken(
    tokenTemplate,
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


# Update Tokens Webhooks by Token

```ts
async updateTokensWebhooksByToken(
  tokenTemplate: string,
  key: string,
  token: string,
  body: TokensWebhooks,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`TokensWebhooks`](../../doc/models/tokens-webhooks.md) | Body, Required | Attributes of "Tokens Webhooks" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const key = 'key0';

const token = 'token6';

const body: TokensWebhooks = {
};

try {
  const { result, ...httpResponse } = await tokenController.updateTokensWebhooksByToken(
    tokenTemplate,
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


# Delete Tokens Webhooks by Token by Id Webhook

```ts
async deleteTokensWebhooksByTokenByIdWebhook(
  tokenTemplate: string,
  idWebhook: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await tokenController.deleteTokensWebhooksByTokenByIdWebhook(
    tokenTemplate,
    idWebhook,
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


# Get Tokens Webhooks by Token by Id Webhook

```ts
async getTokensWebhooksByTokenByIdWebhook(
  tokenTemplate: string,
  idWebhook: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await tokenController.getTokensWebhooksByTokenByIdWebhook(
    tokenTemplate,
    idWebhook,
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


# Get Tokens by Token by Field

:information_source: **Note** This endpoint does not require authentication.

```ts
async getTokensByTokenByField(
  tokenTemplate: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokenTemplate` | `string` | Template, Required | token |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const tokenTemplate = 'tokenTemplate2';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await tokenController.getTokensByTokenByField(
    tokenTemplate,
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

