# RBXScriptConnection

A [signal](RBXScriptSignal.md) returns a connection when you call `Connect`. Some functions list this
return type as `Connection`.

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `bool RBXScriptConnection.Connected` | `true` while the function is listening for the event. | Read only. Also `connected` |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void RBXScriptConnection:Disconnect()` | Stops this function from listening. Other connections keep working. | Also `disconnect` |

## Example

Print the first change to a folder, then stop listening.

```lua
local folder = Instance.new("Folder")
local connection = folder.Changed:Connect(function(property)
	print(property)
end)

folder.Name = "Items"
if connection.Connected then
	connection:Disconnect()
end
folder.Name = "Tools"
```
