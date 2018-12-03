## Exchanges 101

### What is an Exchange?

In urql, we use the concept of exchanges as an extensible way of handling GraphQL operations. In short an exchange will receive an operation from the client and do one of two actions: _forward the operation_ to the next exchange or _return the result_ to the client.

### Do I need to make my own exchanges?

Not at all. Unless otherwise specified, the following exchanges will be in use by default:

 * _dedupExchange_ - Debounces Query operations
 * _cacheExchange_ - Manages caching and refreshing of Query operations
 * _fetchExchange_ - Communicates with the GraphQL server over HTTP/s.

While these exchanges cover most use cases, you can make your own additional exchanges and use them in your application. Additional exchanges could add functionality such as stubbing responses (for use during development), client side monitoring, request metadata injection, etc.

## Making your own exchange

Before you begin, we strongly advise you check out our [exchanges directory](https://github.com/FormidableLabs/urql/tree/master/src/exchanges) for some examples. It is also advised that you write your exchanges in Typescript - it will help you a lot!

### Architecture

Function currying can be a little tricky to explain, so let's start with an example.

```js
const myExchange = ({ forward, subject }) => (ops$) => ...
```

An exchange will receive a single argument with two values:

 * _forward_ - The next Exchange(IO) in the list
 * _subject_ - The subject from which Operations are published

The exchange will return an _ExchangeIO_ - a function which takes a stream of _Operations_ and returns an _Observable\<ExchangeResult\>_.
