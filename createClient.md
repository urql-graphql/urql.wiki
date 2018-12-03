### Description

A function for creating an application wide [Client]().

### Arguments

| Name          | Type      | Default      |  Description                                              |
| ------------- | --------- | ------------- | ------------------------------------------ |
| url           | string    | undefined | Target endpoint URL such as `https://my-target:8080/graphql`.  |
| fetchOptions     | object?   | undefined | Any additional options to pass to fetch.              |
| exchanges     | Exchange[]? | [dedupExchange, cacheExchange, fetchExchange] | An ordered array of Exchanges. |

### Example

```jsx
import { createClient } from 'urql';

const client = createClient({
  url: 'http://my-target:8080/graphql',
  fetchOptions: {
    headers: { 'x-custom-header': 'token 12345' }, 
  },
})
```