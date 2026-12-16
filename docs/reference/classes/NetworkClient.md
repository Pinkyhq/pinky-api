# NetworkClient

Manages the client's connection to a game server.

Inherits: [NetworkPeer](NetworkPeer.md) › [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Ticket | string | read and write | The client's connection ticket. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ConnectionAccepted(string peer, Instance replicator)` | Fires when the client successfully connects to a server. | Not available |
| `event ConnectionFailed(string peer, int code, string reason)` | Fires if the client fails to connect to the server. | Not available |
| `event ConnectionRejected(string peer)` | Reports the peer that rejected a connection. | Not available |

Inherited members are listed on [NetworkPeer](NetworkPeer.md), [Instance](Instance.md).
