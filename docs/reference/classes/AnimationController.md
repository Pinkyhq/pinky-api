# AnimationController

Allows animations to be loaded and applied to a character or model in place of a `Humanoid`.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Array GetPlayingAnimationTracks()` | Returns the animation tracks playing on this controller. |  |
| `Instance LoadAnimation(Instance animation)` | Loads an `Animation` onto an `AnimationController`, returning an `AnimationTrack` that can be used for playback. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event AnimationPlayed(Instance animationTrack)` | Fires whenever the `AnimationController` begins playing an animation. |  |

Inherited members are listed on [Instance](Instance.md).
