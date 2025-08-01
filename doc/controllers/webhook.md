# Webhook

https://trello.com/docs/api/webhook/index.html

```ts
const webhookController = new WebhookController(client);
```

## Class Name

`WebhookController`

## Methods

* [Add Webhooks](../../doc/controllers/webhook.md#add-webhooks)
* [Update Webhooks](../../doc/controllers/webhook.md#update-webhooks)
* [Delete Webhooks by Id Webhook](../../doc/controllers/webhook.md#delete-webhooks-by-id-webhook)
* [Get Webhooks by Id Webhook](../../doc/controllers/webhook.md#get-webhooks-by-id-webhook)
* [Update Webhooks by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-by-id-webhook)
* [Update Webhooks Active by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-active-by-id-webhook)
* [Update Webhooks Callback URL by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-callback-url-by-id-webhook)
* [Update Webhooks Description by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-description-by-id-webhook)
* [Update Webhooks Id Model by Id Webhook](../../doc/controllers/webhook.md#update-webhooks-id-model-by-id-webhook)
* [Get Webhooks by Id Webhook by Field](../../doc/controllers/webhook.md#get-webhooks-by-id-webhook-by-field)


# Add Webhooks

```ts
async addWebhooks(
  key: string,
  token: string,
  body: Webhooks,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Webhooks`](../../doc/models/webhooks.md) | Body, Required | Attributes of "Webhooks" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const key = 'key0';

const token = 'token6';

const body: Webhooks = {
};

try {
  const { result, ...httpResponse } = await webhookController.addWebhooks(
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


# Update Webhooks

```ts
async updateWebhooks(
  key: string,
  token: string,
  body: Webhooks,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Webhooks`](../../doc/models/webhooks.md) | Body, Required | Attributes of "Webhooks" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const key = 'key0';

const token = 'token6';

const body: Webhooks = {
};

try {
  const { result, ...httpResponse } = await webhookController.updateWebhooks(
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


# Delete Webhooks by Id Webhook

```ts
async deleteWebhooksByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await webhookController.deleteWebhooksByIdWebhook(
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


# Get Webhooks by Id Webhook

```ts
async getWebhooksByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await webhookController.getWebhooksByIdWebhook(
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


# Update Webhooks by Id Webhook

```ts
async updateWebhooksByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  body: Webhooks,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Webhooks`](../../doc/models/webhooks.md) | Body, Required | Attributes of "Webhooks" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

const body: Webhooks = {
};

try {
  const { result, ...httpResponse } = await webhookController.updateWebhooksByIdWebhook(
    idWebhook,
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


# Update Webhooks Active by Id Webhook

```ts
async updateWebhooksActiveByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  body: WebhooksActive,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksActive`](../../doc/models/webhooks-active.md) | Body, Required | Attributes of "Webhooks Active" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

const body: WebhooksActive = {
};

try {
  const { result, ...httpResponse } = await webhookController.updateWebhooksActiveByIdWebhook(
    idWebhook,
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


# Update Webhooks Callback URL by Id Webhook

```ts
async updateWebhooksCallbackURLByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  body: WebhooksCallbackURL,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksCallbackURL`](../../doc/models/webhooks-callback-url.md) | Body, Required | Attributes of "Webhooks Callback Url" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

const body: WebhooksCallbackURL = {
};

try {
  const { result, ...httpResponse } = await webhookController.updateWebhooksCallbackURLByIdWebhook(
    idWebhook,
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


# Update Webhooks Description by Id Webhook

```ts
async updateWebhooksDescriptionByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  body: WebhooksDescription,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksDescription`](../../doc/models/webhooks-description.md) | Body, Required | Attributes of "Webhooks Description" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

const body: WebhooksDescription = {
};

try {
  const { result, ...httpResponse } = await webhookController.updateWebhooksDescriptionByIdWebhook(
    idWebhook,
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


# Update Webhooks Id Model by Id Webhook

```ts
async updateWebhooksIdModelByIdWebhook(
  idWebhook: string,
  key: string,
  token: string,
  body: WebhooksIdModel,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`WebhooksIdModel`](../../doc/models/webhooks-id-model.md) | Body, Required | Attributes of "Webhooks Id Model" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const key = 'key0';

const token = 'token6';

const body: WebhooksIdModel = {
};

try {
  const { result, ...httpResponse } = await webhookController.updateWebhooksIdModelByIdWebhook(
    idWebhook,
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


# Get Webhooks by Id Webhook by Field

:information_source: **Note** This endpoint does not require authentication.

```ts
async getWebhooksByIdWebhookByField(
  idWebhook: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idWebhook` | `string` | Template, Required | idWebhook |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idWebhook = 'idWebhook0';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await webhookController.getWebhooksByIdWebhookByField(
    idWebhook,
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

