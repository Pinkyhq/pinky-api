# DataStoreService

Provides access to persistent data stores for the game.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance GetDataStore(string name, string scope = "global")` | Returns the data store for a name and scope. |  |
| `Instance GetGlobalDataStore()` | Returns the default data store. |  |
| `Instance GetOrderedDataStore(string name, string scope = "global")` | Get an `OrderedDataStore` given a name and optional scope. |  |
| `int GetRequestBudgetForRequestType(DataStoreRequestType requestType)` | Returns the number of requests that can be made by the given request type. |  |

Inherited members are listed on [Instance](Instance.md).
