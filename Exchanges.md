### What is an Exchange?

In urql, we use the concept of exchanges as an extensible way of handling GraphQL operations. In short an exchange will receive an operation from the client and do one of two actions: _forward the operation_ to the next exchange or _return the result_ to the client.

### Do I need to make my own exchanges?

Not at all. Unless otherwise specified, the following exchanges will be in use by default:

 * _dedupExchange_ - Debounces Query operations
 * _cacheExchange_ - Manages caching and refreshing of Query operations
 * _fetchExchange_ - Communicates with the GraphQL server over HTTP/s.

While these exchanges cover most use cases, you can make your own additional exchanges and use them in your application. Additional exchanges could add functionality such as stubbing responses (for use during development), client side monitoring, request metadata injection, etc.


