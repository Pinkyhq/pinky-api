# GlobalDataStore

An object that exposes methods to access a single data store.

Inherits: [Instance](Instance.md)

Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Variant GetAsync(string key)` | Returns the value stored under the specified key. | Yields |
| `Variant IncrementAsync(string key, int delta)` | Increments the value of a key by the provided amount (both must be integers). | Yields |
| `Connection OnUpdate(string key, Function callback)` | Sets a callback function to be executed any time the value associated with a key is changed. |  |
| `void SetAsync(string key, Variant value)` | Sets the value of the data store for the given key. | Yields |
| `Tuple UpdateAsync(string key, Function transformFunction)` | Updates a key's value with a value from the specified callback function. | Yields |

Inherited members are listed on [Instance](Instance.md).
