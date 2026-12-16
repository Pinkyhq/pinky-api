# RemoteFunction

Calls a function across the network and waits for its result.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple InvokeClient(Instance player, Tuple arguments)` | Calls `OnClientInvoke` on the specified client and waits for its return values. | Yields |
| `Tuple InvokeServer(Tuple arguments)` | Calls `OnServerInvoke` on the server and waits for its return values. | Yields |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event RemoteOnInvokeClient(int id, Tuple arguments)` | Carries a request ID and arguments for a client invocation. | Not available |
| `event RemoteOnInvokeError(int id, string arguments)` | Reports an invocation error and its request ID. | Not available |
| `event RemoteOnInvokeServer(int id, Instance player, Tuple arguments)` | Carries the request ID, player, and arguments for a server invocation. | Not available |
| `event RemoteOnInvokeSuccess(int id, Tuple arguments)` | Reports the return values for a completed request. | Not available |

## Callbacks

| Signature | Description | Notes |
| --- | --- | --- |
| `callback OnClientInvoke(Tuple arguments)` | Handles a request sent to this client by the server. |  |
| `callback OnServerInvoke(Instance player, Tuple arguments)` | Handles a client request with the calling player and the supplied arguments. |  |

Inherited members are listed on [Instance](Instance.md).
