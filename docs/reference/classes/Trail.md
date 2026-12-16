# Trail

Used to create a trail effect between two attachments.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Attachment0 | Object | read and write | Along with `Trail.Attachment1`, determines where the trail will start drawing its segments. |  |
| Attachment1 | Object | read and write | Along with `Trail.Attachment0`, determines where the trail will start drawing its segments. |  |
| Color | ColorSequence | read and write | The color of the trail throughout its lifetime. |  |
| Enabled | bool | read and write | Determines whether the trail will be drawn or not. |  |
| FaceCamera | bool | read and write | Determines whether the trail will always face the camera, regardless of its orientation. |  |
| Lifetime | float | read and write | Determines how long each segment in a trail will last, in seconds. |  |
| LightEmission | float | read and write | Determines to what degree the colors of the trail are blended with the colors behind it. |  |
| MinLength | float | read and write | Sets the minimum length of the trail. |  |
| Texture | Content | read and write | The content ID of the texture to be displayed on the trail. |  |
| TextureLength | float | read and write | Sets the length of the trail's texture, dependent on `Trail.TextureMode`. |  |
| TextureMode | TextureMode | read and write | Determines the manner in which the `Trail.Texture` scales, repeats, and moves along with the trail's attachments. |  |
| Transparency | NumberSequence | read and write | Sets the transparency of the trail's segments over its `Trail.Lifetime`. |  |

Inherited members are listed on [Instance](Instance.md).
