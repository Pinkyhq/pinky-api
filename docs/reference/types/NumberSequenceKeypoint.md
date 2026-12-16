# NumberSequenceKeypoint

A value at a particular time in a `NumberSequence`, with an envelope for variation.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `NumberSequenceKeypoint NumberSequenceKeypoint.new(float time, float value)` | Creates a keypoint with the given time, value, and optional envelope. |  |
| `NumberSequenceKeypoint NumberSequenceKeypoint.new(float time, float value, float envelope)` | Creates a keypoint with the given time, value, and optional envelope. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `float NumberSequenceKeypoint.Envelope` | The amount of variance allowed from the value. |  |
| `float NumberSequenceKeypoint.Time` | The relative time at which the keypoint is positioned. |  |
| `float NumberSequenceKeypoint.Value` | The base value of the keypoint. |  |

## Operators

- `==`
