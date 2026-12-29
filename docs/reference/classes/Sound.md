# Sound

An object that emits sound.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| EmitterSize | float | read and write | The distance in studs at which a positional sound starts to fade. |  |
| IsLoaded | bool | read only | Whether the sound has loaded and is ready to play. |  |
| IsPaused | bool | read only | Whether playback is inactive. |  |
| IsPlaying | bool | read only | Whether the sound is playing. |  |
| Looped | bool | read and write | Sets whether or not the `Sound` repeats once it has finished playing. |  |
| MaxDistance | float | read and write | The upper distance limit in studs for the sound's volume falloff. |  |
| MinDistance | float | read and write | The distance in studs at which a positional sound starts to fade. | Deprecated: use EmitterSize |
| Pitch | float | read and write | Sets how high pitched and fast a `Sound` is when it is played. | Deprecated: use PlaybackSpeed |
| PlayOnRemove | bool | read and write | When `true`, the `Sound` will play when it is removed from the game. |  |
| PlaybackLoudness | double | read only | The average of the channels' root mean square (RMS) levels multiplied by 1,000. With no samples the value is `0`. Amplified sounds can exceed 1,000. |  |
| PlaybackSpeed | float | read and write | Determines the speed at which a `Sound` will play, with higher values causing the sound to play faster and at a higher pitch. |  |
| Playing | bool | read and write | Indicates whether the `Sound` is playing. |  |
| RollOffMode | RollOffMode | read and write | Determines how a positional sound fades with distance. |  |
| SoundGroup | Object | read and write | The `SoundGroup` that is linked to this `Sound`. |  |
| SoundId | Content | read and write | Content ID of the sound file to associate with the `Sound`. |  |
| TimeLength | double | read only | The length of the `Sound` in seconds. |  |
| TimePosition | double | read and write | Progress of the `Sound` in seconds. |  |
| Volume | float | read and write | The volume of the `Sound`. |  |
| isPlaying | bool | read only | Another name for `IsPlaying`. | Deprecated: use IsPlaying |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Pause()` | Pauses playback of the `Sound` if it is playing. |  |
| `void Play()` | Plays the `Sound`. |  |
| `void Resume()` | Resumes the `Sound`. |  |
| `void Stop()` | Stops the `Sound`. |  |
| `void pause()` | Another name for `Pause`. | Deprecated: use Pause |
| `void play()` | Another name for `Play`. | Deprecated: use Play |
| `void stop()` | Another name for `Stop`. | Deprecated: use Stop |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event DidLoop(string soundId, int numOfTimesLooped)` | Fires whenever the `Sound` loops. |  |
| `event Ended(string soundId)` | Fires when the `Sound` has completed playback and stopped. |  |
| `event Loaded(string soundId)` | Fires when the `Sound` is loaded. |  |
| `event Paused(string soundId)` | Fires whenever the `Sound` is paused using `Sound.Pause`. |  |
| `event Played(string soundId)` | Fires whenever the `Sound` is played using `Sound.Play`. |  |
| `event Resumed(string soundId)` | Fires when the `Sound` is resumed using `Sound.Resume`. |  |
| `event Stopped(string soundId)` | Fires when the `Sound` is stopped through using `Sound.Stop`. |  |

Inherited members are listed on [Instance](Instance.md).
