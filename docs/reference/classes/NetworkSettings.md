# NetworkSettings

Stores network settings. The send rates below are stored preferences. Changing them does not set
the rate at which the room sends packets.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| ArePhysicsRejectionsReported | bool | read and write | Whether to report rejected physics updates. |  |
| CanSendPacketBufferLimit | int | read and write | The packet buffer limit used to decide whether more data can be sent. |  |
| ClientPhysicsSendRate | float | read and write | The stored client physics send rate, clamped to the range `0.1` to `120`. |  |
| DataGCRate | float | read and write | The stored cleanup rate for replicated data, clamped to the range `2` to `60`. |  |
| DataMtuAdjust | int | read and write | The adjustment to the maximum size of a data packet. |  |
| DataSendPriority | PacketPriority | read and write | The transmission priority of data packets. |  |
| DataSendRate | float | read and write | The stored data send rate, clamped to the range `5` to `120`. |  |
| EnableHeavyCompression | bool | read and write | Whether to use additional compression for network traffic. |  |
| ExperimentalPhysicsEnabled | bool | read and write | Controls whether the engine uses network ownership for physics. |  |
| IncommingReplicationLag | double | read and write | The simulated delay applied to incoming updates. |  |
| IsQueueErrorComputed | bool | read and write | Whether to calculate the send queue error. |  |
| IsThrottledByCongestionControl | bool | read and write | Whether congestion control limits the send rate. |  |
| IsThrottledByOutgoingBandwidthLimit | bool | read and write | Whether the outgoing bandwidth limit restricts the send rate. |  |
| MaxDataModelSendBuffer | int | read and write | Another name for `CanSendPacketBufferLimit`. | Deprecated: use CanSendPacketBufferLimit |
| NetworkOwnerRate | float | read and write | The update rate for network ownership. |  |
| PhysicsMtuAdjust | int | read and write | The adjustment to the maximum physics packet size, clamped to the range `-1000` to `0`. |  |
| PhysicsReceive | PhysicsReceiveMethod | read and write | How to apply received physics updates. |  |
| PhysicsSend | PhysicsSendMethod | read and write | How to choose physics updates to send. |  |
| PhysicsSendPriority | PacketPriority | read and write | The transmission priority of physics packets. |  |
| PhysicsSendRate | float | read and write | The stored physics send rate, clamped to the range `0.1` to `120`. |  |
| PreferredClientPort | int | read and write | The preferred network port for the client. |  |
| PrintBits | bool | read and write | Whether to log bit counts. |  |
| PrintEvents | bool | read and write | Whether to log event traffic. |  |
| PrintFilters | bool | read and write | Whether to log filtering decisions. |  |
| PrintInstances | bool | read and write | Whether to log replicated instances. |  |
| PrintPhysicsErrors | bool | read and write | Whether debug messages will be printed to the output pertaining to physics replication errors. |  |
| PrintProperties | bool | read and write | Whether to log replicated properties. |  |
| PrintSplitMessage | bool | read and write | Whether to log messages split across packets. |  |
| PrintStreamInstanceQuota | bool | read and write | Whether debug information is printed to the output regarding the replication of instances when `Workspace.StreamingEnabled` is set to `true`. |  |
| PrintTouches | bool | read and write | Whether to log touch notifications. |  |
| ReceiveRate | double | read and write | The rate used to initialize job statistics. |  |
| RenderStreamedRegions | bool | read and write | Whether regions of space that are being streamed to the client will be outlined in red. |  |
| ReportStatURL | string | read and write | The destination for network statistics. | Deprecated |
| SendPacketBufferLimit | int | read and write | The limit on the outgoing packet buffer. |  |
| ShowActiveAnimationAsset | bool | read and write | Whether a label will be shown above each player character's head, showing the current animation being played. |  |
| TouchSendRate | float | read and write | The stored touch notification rate, clamped to the range `1` to `120`. |  |
| TrackDataTypes | bool | read and write | Whether to record traffic by data type. |  |
| TrackPhysicsDetails | bool | read and write | Whether to record detailed physics traffic statistics. |  |
| UseInstancePacketCache | bool | read and write | Whether to reuse cached instance packets. |  |
| UsePhysicsPacketCache | bool | read and write | Whether to reuse cached physics packets. |  |
| WaitingForCharacterLogRate | int | read and write | How often to log waits for a character. | Deprecated |

Inherited members are listed on [Instance](Instance.md).
