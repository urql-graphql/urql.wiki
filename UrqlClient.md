# UrqlClient

Component responsible for implementing the [Client](../Client) utility in React.

## Type parameters
#### MutationDeclarations 

## Hierarchy

 `Component`<[ClientProps](../interfaces/clientprops.md)<`MutationDeclarations`>, [ClientState](../interfaces/clientstate.md)<`MutationDeclarations`>>

**↳ UrqlClient**

### Props

* [children](clientprops.md#children)
* [client](clientprops.md#client)
* [mutations](clientprops.md#mutations)
* [query](clientprops.md#query)

---

## Props

<a id="children"></a>

###  children

**● children**: *`function`*

*Defined in [components/client.tsx:22](https://github.com/FormidableLabs/urql/blob/f54aafc/src/components/client.tsx#L22)*

#### Type declaration
▸(obj: *[ChildArgs](childargs.md)<`MutationDeclarations`>*): `ReactNode`

**Parameters:**

| Name | Type |
| ------ | ------ |
| obj | [ChildArgs](childargs.md)<`MutationDeclarations`> |

**Returns:** `ReactNode`

___
<a id="client"></a>

###  client

**● client**: *[Client](client.md)*

*Defined in [components/client.tsx:21](https://github.com/FormidableLabs/urql/blob/f54aafc/src/components/client.tsx#L21)*

___
<a id="mutations"></a>

### `<Optional>` mutations

**● mutations**: *`object`*

*Defined in [components/client.tsx:24](https://github.com/FormidableLabs/urql/blob/f54aafc/src/components/client.tsx#L24)*

#### Type declaration

___
<a id="query"></a>

### `<Optional>` query

**● query**: *[Query](query.md)*

*Defined in [components/client.tsx:23](https://github.com/FormidableLabs/urql/blob/f54aafc/src/components/client.tsx#L23)*

___