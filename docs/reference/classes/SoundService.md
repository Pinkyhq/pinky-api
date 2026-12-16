# SoundService

A service that determines various aspects of how the audio engine works.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AmbientReverb | ReverbType | read and write | Selects the reverberation preset for the sound environment. |  |
| DistanceFactor | float | read and write | The number of studs to be considered a meter by `SoundService` when simulating the Doppler effect for `Sound`. |  |
| DopplerScale | float | read and write | Degree to which the pitch of a `Sound` varies due to the Doppler effect. |  |
| RespectFilteringEnabled | bool | not scriptable | The setting for filtering sound playback requested by a client. |  |
| RolloffScale | float | read and write | Controls how quickly positional sounds fade with distance. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple GetListener()` | Returns the current listener type used by `Sound`, as well as what that listener is set to. |  |
| `void PlayLocalSound(Instance sound)` | Plays a copy of a `Sound` locally, such that it will only be heard by the client calling this method. |  |
| `void SetListener(ListenerType listenerType, Tuple listener)` | Sets the listener used by `Sound`. |  |

Inherited members are listed on [Instance](Instance.md).
