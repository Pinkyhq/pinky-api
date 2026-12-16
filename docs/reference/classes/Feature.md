# Feature

A base class for features that connect parts with a motor.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| FaceId | NormalId | read and write | Selects the face of the parent on which the object sits. |  |
| InOut | InOut | read and write | Controls how the `Feature` is positioned on it's parent's surface, in correspondence to the `Feature`'s `Feature.LeftRight` and `Feature.TopBottom` properties. |  |
| LeftRight | LeftRight | read and write | Controls whether the feature is shifted to the left, center, or right on the surface. |  |
| TopBottom | TopBottom | read and write | Controls whether the feature is shifted to the top, center, or bottom on the surface. |  |

Inherited members are listed on [Instance](Instance.md).
