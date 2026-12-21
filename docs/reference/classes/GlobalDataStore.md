# GlobalDataStore

Provides access to one data store. Keys must be 1 to 49 bytes long. The callbacks for `OnUpdate` and
`UpdateAsync` cannot yield (pause and resume later).

Inherits: [Instance](Instance.md)

Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Variant GetAsync(string key)` | Returns the value stored under the specified key. | Yields |
| `Variant IncrementAsync(string key, int delta)` | Adds an integer to the stored integer and returns the result. The default increment is `1`. | Yields |
| `Connection OnUpdate(string key, Function callback)` | Subscribes to value updates. An invalid key returns a disconnected connection. |  |
| `void SetAsync(string key, Variant value)` | Writes the value. The encoded value must be smaller than 65,536 bytes. | Yields |
| `Tuple UpdateAsync(string key, Function transformFunction)` | Passes the current value to the callback and saves its first result, up to 65,536 encoded bytes. Returning `nil` or no results cancels the write. | Yields |

Inherited members are listed on [Instance](Instance.md).
