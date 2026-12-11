# RemoteFunction

Inherits: [Instance](Instance.md)

## Functions

| Signature | Notes |
| --- | --- |
| `Tuple InvokeClient(Instance player, Tuple arguments)` | Yields |
| `Tuple InvokeServer(Tuple arguments)` | Yields |

## Events

| Signature | Notes |
| --- | --- |
| `event RemoteOnInvokeClient(int id, Tuple arguments)` | Not available |
| `event RemoteOnInvokeError(int id, string arguments)` | Not available |
| `event RemoteOnInvokeServer(int id, Instance player, Tuple arguments)` | Not available |
| `event RemoteOnInvokeSuccess(int id, Tuple arguments)` | Not available |

## Callbacks

| Signature | Notes |
| --- | --- |
| `callback OnClientInvoke(Tuple arguments)` |  |
| `callback OnServerInvoke(Instance player, Tuple arguments)` |  |

Inherited members are listed on [Instance](Instance.md).
