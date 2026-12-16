# Mouse

Provides pointer position, target, and button events.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Hit | CoordinateFrame | read only | The `CFrame` of the mouse's position in 3D space. |  |
| Icon | Content | read and write | The content ID of the image used as the `Mouse` icon. |  |
| Origin | CoordinateFrame | read only | A `CFrame` positioned at the `Workspace.CurrentCamera` and oriented toward the mouse's 3D position. |  |
| Target | Object | read only | The object in 3D space the `Mouse` is pointing to. |  |
| TargetFilter | Object | read and write | Determines an object (and its descendants) to be ignored when determining `Mouse.Hit` and `Mouse.Target`. |  |
| TargetSurface | NormalId | read only | Indicates the `NormalId` of the `BasePart` surface at which the mouse is pointing. |  |
| UnitRay | Ray | read only | A `Ray` directed toward the mouse's world position, originating from the `Workspace.CurrentCamera` world position. |  |
| ViewSizeX | int | read only | Describes the width of the game window in pixels. |  |
| ViewSizeY | int | read only | Describes the height of the game window in pixels. |  |
| X | int | read only | Describes the X (horizontal) component of the mouse's position on the screen. |  |
| Y | int | read only | Describes the Y (vertical) component of the mouse's screen position. |  |
| hit | CoordinateFrame | read only | Another name for `Hit`. | Deprecated: use Hit |
| target | Object | read only | Another name for `Target`. | Deprecated: use Target |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Button1Down()` | Fires when the left mouse button is pressed. |  |
| `event Button1Up()` | Fires when the left mouse button is released. |  |
| `event Button2Down()` | Fires when the right mouse button is pressed. |  |
| `event Button2Up()` | Fires when the right mouse button is released. |  |
| `event Idle()` | Fired during every heartbeat that the mouse isn't being passed to another mouse event. |  |
| `event KeyDown(string key)` | Fires when a Key is pressed. | Deprecated: use UserInputService.InputBegan |
| `event KeyUp(string key)` | Fires when a Key is released. | Deprecated: use UserInputService.InputEnded |
| `event Move()` | Fires when the mouse is moved. |  |
| `event WheelBackward()` | Fires when the mouse wheel scrolls backward. |  |
| `event WheelForward()` | Fires when the mouse wheel is scrolled forwards. |  |
| `event keyDown(string key)` | Another name for `KeyDown`. | Deprecated: use UserInputService.InputBegan |

Inherited members are listed on [Instance](Instance.md).
