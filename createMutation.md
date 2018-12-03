### Description

Create a [Mutation](Mutation) from a mutation query.

### Arguments

| Name          | Type      | Description                                              |
| ------------- | --------- | -------------------------------------------------------- |
| query         | string    | A GraphQL query string.     |
| variables     | object?   | A collection of GraphQL query variables. |

### Example

```jsx
import { createQuery } from 'urql';

const queryString = `
query {
  todos {
    id
    text
  }
}
`

const query = createQuery(queryString);
```