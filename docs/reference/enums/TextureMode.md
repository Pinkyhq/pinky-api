# TextureMode

Determines how a texture is mapped along a `Trail`.

| Item | Value | Description |
| --- | --- | --- |
| Stretch | 0 | For a `Trail`, the texture will stretch out based on the lifetime of the trail, and shrink inwards if the trail's attachments stop moving. |
| Wrap | 1 | Repeats the texture along a trail as its length changes. |
| Static | 2 | Leaves each section of the texture in place as the trail grows. |
