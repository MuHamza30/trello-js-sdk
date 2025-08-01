
# Custom Query Parameter



Documentation for accessing and setting credentials for api_token.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| token | `string` | - | `token` |



**Note:** Auth credentials can be set using `apiTokenCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'trello-sdk';

const client = new Client({
  apiTokenCredentials: {
    'token': 'token'
  },
});
```


