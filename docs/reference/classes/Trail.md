# Trail

Stores the settings for a trail between two attachments. The client does not draw the trail.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Attachment0 | Object | read and write | One end of the trail. |  |
| Attachment1 | Object | read and write | The other end of the trail. |  |
| Color | ColorSequence | read and write | The color of the trail throughout its lifetime. |  |
| Enabled | bool | read and write | Whether the trail is enabled. |  |
| FaceCamera | bool | read and write | The preference for facing the camera. |  |
| Lifetime | float | read and write | Segment lifetime in seconds, clamped between `0.01` and `20`. |  |
| LightEmission | float | read and write | The blend setting, clamped between `0` and `1`. |  |
| MinLength | float | read and write | Minimum segment length, clamped to at least `0`. |  |
| Texture | Content | read and write | The content ID of the texture to be displayed on the trail. |  |
| TextureLength | float | read and write | Stored texture length, clamped to at least `0.1`. |  |
| TextureMode | TextureMode | read and write | The stored setting for how the trail texture repeats or stretches. |  |
| Transparency | NumberSequence | read and write | Sets the transparency of the trail's segments over its `Trail.Lifetime`. |  |

Inherited members are listed on [Instance](Instance.md).
