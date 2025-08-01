
# Getting Started with Trello

## Introduction

This document describes the REST API of Trello as published by Trello.com.

- <a href='https://trello.com/docs/index.html' target='_blank'>Official Documentation</a>
- <a href='https://trello.com/docs/api' target='_blank'>The HTML pages that were scraped in order to generate this specification.</a>

Find out more here: [https://developers.trello.com](https://developers.trello.com)

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install trello-sdk@1.0.0
```

For additional package details, see the [Npm page for the trello-sdk@1.0.0 npm](https://www.npmjs.com/package/trello-sdk/v/1.0.0).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| apiKeyCredentials | [`ApiKeyCredentials`](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The credential object for apiKey |
| apiTokenCredentials | [`ApiTokenCredentials`](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter-1.md) | The credential object for apiToken |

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

## Authorization

This API uses the following authentication schemes.

* [`api_key (Custom Query Parameter)`](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)
* [`api_token (Custom Query Parameter)`](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/auth/custom-query-parameter-1.md)

## List of APIs

* [Action](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/action.md)
* [Batch](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/batch.md)
* [Board](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/board.md)
* [Card](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/card.md)
* [Checklist](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/checklist.md)
* [Label](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/label.md)
* [List](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/list.md)
* [Member](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/member.md)
* [Notification](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/notification.md)
* [Organization](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/organization.md)
* [Search](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/search.md)
* [Session](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/session.md)
* [Token](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/token.md)
* [Type](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/type.md)
* [Webhook](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/controllers/webhook.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/proxy-settings.md)

### HTTP

* [HttpRequest](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/MuHamza30/trello-js-sdk/tree/1.0.0/doc/api-error.md)

