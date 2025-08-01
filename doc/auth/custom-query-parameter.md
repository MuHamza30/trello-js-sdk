
# Custom Query Parameter



Documentation for accessing and setting credentials for api_key.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| key | `string` | - | `key` |



**Note:** Auth credentials can be set using `apiKeyCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'trello-sdk';

const client = new Client({
  apiKeyCredentials: {
    'key': 'key'
  },
});
```


