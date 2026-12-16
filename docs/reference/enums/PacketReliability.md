# PacketReliability

The delivery and ordering policy for packets.

| Item | Value | Description |
| --- | --- | --- |
| UNRELIABLE | 0 | Allows packet loss. |
| UNRELIABLE_SEQUENCED | 1 | Discards out-of-date packets and allows loss. |
| RELIABLE | 2 | Requests delivery without enforcing order. |
| RELIABLE_ORDERED | 3 | Requests delivery in sending order. |
| RELIABLE_SEQUENCED | 4 | Requests reliable delivery of the latest update in sequence. |
