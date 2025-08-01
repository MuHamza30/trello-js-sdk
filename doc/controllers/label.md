# Label

https://trello.com/docs/api/label/index.html

```ts
const labelController = new LabelController(client);
```

## Class Name

`LabelController`

## Methods

* [Add Labels](../../doc/controllers/label.md#add-labels)
* [Delete Labels by Id Label](../../doc/controllers/label.md#delete-labels-by-id-label)
* [Get Labels by Id Label](../../doc/controllers/label.md#get-labels-by-id-label)
* [Update Labels by Id Label](../../doc/controllers/label.md#update-labels-by-id-label)
* [Get Labels Board by Id Label](../../doc/controllers/label.md#get-labels-board-by-id-label)
* [Get Labels Board by Id Label by Field](../../doc/controllers/label.md#get-labels-board-by-id-label-by-field)
* [Update Labels Color by Id Label](../../doc/controllers/label.md#update-labels-color-by-id-label)
* [Update Labels Name by Id Label](../../doc/controllers/label.md#update-labels-name-by-id-label)


# Add Labels

```ts
async addLabels(
  key: string,
  token: string,
  body: Labels,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Labels`](../../doc/models/labels.md) | Body, Required | Attributes of "Labels" to be added. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const key = 'key0';

const token = 'token6';

const body: Labels = {
};

try {
  const { result, ...httpResponse } = await labelController.addLabels(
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


# Delete Labels by Id Label

```ts
async deleteLabelsByIdLabel(
  idLabel: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await labelController.deleteLabelsByIdLabel(
    idLabel,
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


# Get Labels by Id Label

```ts
async getLabelsByIdLabel(
  idLabel: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: color, idBoard, name or uses<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await labelController.getLabelsByIdLabel(
    idLabel,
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


# Update Labels by Id Label

```ts
async updateLabelsByIdLabel(
  idLabel: string,
  key: string,
  token: string,
  body: Labels,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`Labels`](../../doc/models/labels.md) | Body, Required | Attributes of "Labels" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const key = 'key0';

const token = 'token6';

const body: Labels = {
};

try {
  const { result, ...httpResponse } = await labelController.updateLabelsByIdLabel(
    idLabel,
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


# Get Labels Board by Id Label

```ts
async getLabelsBoardByIdLabel(
  idLabel: string,
  key: string,
  token: string,
  fields?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `fields` | `string \| undefined` | Query, Optional | all or a comma-separated list of: closed, dateLastActivity, dateLastView, desc, descData, idOrganization, invitations, invited, labelNames, memberships, name, pinned, powerUps, prefs, shortLink, shortUrl, starred, subscribed or url<br><br>**Default**: `'all'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const key = 'key0';

const token = 'token6';

const fields = 'all';

try {
  const { result, ...httpResponse } = await labelController.getLabelsBoardByIdLabel(
    idLabel,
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


# Get Labels Board by Id Label by Field

```ts
async getLabelsBoardByIdLabelByField(
  idLabel: string,
  field: string,
  key: string,
  token: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `field` | `string` | Template, Required | field |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const field = 'field6';

const key = 'key0';

const token = 'token6';

try {
  const { result, ...httpResponse } = await labelController.getLabelsBoardByIdLabelByField(
    idLabel,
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


# Update Labels Color by Id Label

```ts
async updateLabelsColorByIdLabel(
  idLabel: string,
  key: string,
  token: string,
  body: LabelsColor,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`LabelsColor`](../../doc/models/labels-color.md) | Body, Required | Attributes of "Labels Color" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const key = 'key0';

const token = 'token6';

const body: LabelsColor = {
};

try {
  const { result, ...httpResponse } = await labelController.updateLabelsColorByIdLabel(
    idLabel,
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


# Update Labels Name by Id Label

```ts
async updateLabelsNameByIdLabel(
  idLabel: string,
  key: string,
  token: string,
  body: LabelsName,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idLabel` | `string` | Template, Required | idLabel |
| `key` | `string` | Query, Required | <a href="https://trello.com/1/appKey/generate"  target="_blank">Generate your application key</a> |
| `token` | `string` | Query, Required | <a href="https://trello.com/docs/gettingstarted/index.html#getting-a-token-from-a-user"  target="_blank">Getting a token from a user</a> |
| `body` | [`LabelsName`](../../doc/models/labels-name.md) | Body, Required | Attributes of "Labels Name" to be updated. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const idLabel = 'idLabel8';

const key = 'key0';

const token = 'token6';

const body: LabelsName = {
};

try {
  const { result, ...httpResponse } = await labelController.updateLabelsNameByIdLabel(
    idLabel,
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

