# RemoteEvent

Sends a one-way event between the client and the server without waiting for a reply.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void FireAllClients(Tuple arguments)` | Fires the `RemoteEvent.OnClientEvent` event for each connected client. |  |
| `void FireClient(Instance player, Tuple arguments)` | Fires the `RemoteEvent.OnClientEvent` event for a specific client. |  |
| `void FireServer(Tuple arguments)` | Fires the `RemoteEvent.OnServerEvent` event on the server from one connected client. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event OnClientEvent(Tuple arguments)` | Fires on the receiving client when the server sends an event. |  |
| `event OnServerEvent(Instance player, Tuple arguments)` | Fires on the server with the sending player followed by the arguments from the client. |  |

Inherited members are listed on [Instance](Instance.md).
