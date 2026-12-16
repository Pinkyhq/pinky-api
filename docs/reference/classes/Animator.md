# Animator

Responsible for the playback and replication of `Animation`.

Inherits: [Instance](Instance.md)

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Instance LoadAnimation(Instance animation)` | Loads an `Animation` onto an `Animator`, returning an `AnimationTrack`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event OnAdjustSpeed(Content animation, float speed)` | Reports a playback speed change for the specified animation. |  |
| `event OnAdjustWeight(Content animation, float weight, float fadeTime)` | Reports a change in animation weight and the time to fade to it. |  |
| `event OnPlay(Content animation, float fadeTime, float weight, float speed)` | Reports playback of an animation with its fade time, weight, and speed. |  |
| `event OnSetTimePosition(Content animation, float timePosition)` | Reports a change to the playback position of an animation. |  |
| `event OnStop(Content animation, float fadeTime)` | Reports a request to stop an animation over the given fade time. |  |

Inherited members are listed on [Instance](Instance.md).
