# GlobalDataStore

Inherits: [Instance](Instance.md)

Not creatable

## Functions

| Signature | Notes |
| --- | --- |
| `Variant GetAsync(string key)` | Yields |
| `Variant IncrementAsync(string key, int delta)` | Yields |
| `Connection OnUpdate(string key, Function callback)` |  |
| `void SetAsync(string key, Variant value)` | Yields |
| `Tuple UpdateAsync(string key, Function transformFunction)` | Yields |

Inherited members are listed on [Instance](Instance.md).
