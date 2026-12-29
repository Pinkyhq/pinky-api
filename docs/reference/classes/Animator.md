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
| `event OnAdjustSpeed(Content animation, float speed)` | Reports a playback speed change for the specified animation. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event OnAdjustWeight(Content animation, float weight, float fadeTime)` | Reports a change in animation weight and the time to fade to it. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event OnPlay(Content animation, float fadeTime, float weight, float speed)` | Reports playback of an animation with its fade time, weight, and speed. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event OnSetTimePosition(Content animation, float timePosition)` | Reports a change to the playback position of an animation. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event OnStop(Content animation, float fadeTime)` | Reports a request to stop an animation over the given fade time. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |

Inherited members are listed on [Instance](Instance.md).
