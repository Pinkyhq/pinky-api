# RBXScriptSignal

An event such as `workspace.ChildAdded` gives you a signal. Some functions also return signals, listed as
`EventInstance` in the reference.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `RBXScriptConnection RBXScriptSignal:Connect(Function callback)` | Calls the function each time the event fires, passing it the event's arguments. Keep the [connection](RBXScriptConnection.md) to stop listening later. | Also `connect` |
| `Tuple RBXScriptSignal:Wait()` | Waits for the next time the event fires and returns its arguments. | Yields. Also `wait` |

For events marked **Not available to game scripts**, `Connect` returns a disconnected connection and
`Wait` never resumes.

## Example

Print the name of the next child added to the workspace.

```lua
local child = workspace.ChildAdded:Wait()
print(child.Name)
```
