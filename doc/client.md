
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](../doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| apiKeyCredentials | [`ApiKeyCredentials`](auth/custom-query-parameter.md) | The credential object for apiKey |
| apiTokenCredentials | [`ApiTokenCredentials`](auth/custom-query-parameter-1.md) | The credential object for apiToken |

The API client can be initialized as follows:

```ts
import { Client } from 'trello-sdk';

const client = new Client({
  apiKeyCredentials: {
    'key': 'key'
  },
  apiTokenCredentials: {
    'token': 'token'
  },
  timeout: 0,
});
```

## Trello Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| action | Gets ActionController |
| batch | Gets BatchController |
| board | Gets BoardController |
| card | Gets CardController |
| checklist | Gets ChecklistController |
| label | Gets LabelController |
| list | Gets ListController |
| member | Gets MemberController |
| notification | Gets NotificationController |
| organization | Gets OrganizationController |
| search | Gets SearchController |
| session | Gets SessionController |
| token | Gets TokenController |
| type | Gets TypeController |
| webhook | Gets WebhookController |

