# TeleportState

Determines the current teleportation state of a player.

| Item | Value | Description |
| --- | --- | --- |
| RequestedFromServer | 0 | The server has requested that the client teleport. |
| Started | 1 | The client has started attempting to teleport. |
| WaitingForServer | 2 | The client is waiting for the server to respond to the teleport request. |
| Failed | 3 | The teleport failed. |
| InProgress | 4 | The player is transferring to the destination. |
