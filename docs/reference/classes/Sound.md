# Sound

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| EmitterSize | float | read and write |  |
| IsLoaded | bool | read only |  |
| IsPaused | bool | read only |  |
| IsPlaying | bool | read only |  |
| Looped | bool | read and write |  |
| MaxDistance | float | read and write |  |
| MinDistance | float | read and write | Deprecated: use MinDistance |
| Pitch | float | read and write | Deprecated: use Pitch |
| PlayOnRemove | bool | read and write |  |
| PlaybackLoudness | double | read only |  |
| PlaybackSpeed | float | read and write |  |
| Playing | bool | read and write |  |
| RollOffMode | RollOffMode | read and write |  |
| SoundGroup | Object | read and write |  |
| SoundId | Content | read and write |  |
| TimeLength | double | read only |  |
| TimePosition | double | read and write |  |
| Volume | float | read and write |  |
| isPlaying | bool | read only | Deprecated: use IsPlaying |

## Functions

| Signature | Notes |
| --- | --- |
| `void Pause()` |  |
| `void Play()` |  |
| `void Resume()` |  |
| `void Stop()` |  |
| `void pause()` | Deprecated: use Pause |
| `void play()` | Deprecated: use Play |
| `void stop()` | Deprecated: use Stop |

## Events

| Signature | Notes |
| --- | --- |
| `event DidLoop(string soundId, int numOfTimesLooped)` |  |
| `event Ended(string soundId)` |  |
| `event Loaded(string soundId)` |  |
| `event Paused(string soundId)` |  |
| `event Played(string soundId)` |  |
| `event Resumed(string soundId)` |  |
| `event Stopped(string soundId)` |  |

Inherited members are listed on [Instance](Instance.md).
