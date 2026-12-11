# Mouse

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| Hit | CoordinateFrame | read only |  |
| Icon | Content | read and write |  |
| Origin | CoordinateFrame | read only |  |
| Target | Object | read only |  |
| TargetFilter | Object | read and write |  |
| TargetSurface | NormalId | read only |  |
| UnitRay | Ray | read only |  |
| ViewSizeX | int | read only |  |
| ViewSizeY | int | read only |  |
| X | int | read only |  |
| Y | int | read only |  |
| hit | CoordinateFrame | read only | Deprecated: use Hit |
| target | Object | read only | Deprecated: use Target |

## Events

| Signature | Notes |
| --- | --- |
| `event Button1Down()` |  |
| `event Button1Up()` |  |
| `event Button2Down()` |  |
| `event Button2Up()` |  |
| `event Idle()` |  |
| `event KeyDown(string key)` | Deprecated: use UserInputService.InputBegan |
| `event KeyUp(string key)` | Deprecated: use UserInputService.InputEnded |
| `event Move()` |  |
| `event WheelBackward()` |  |
| `event WheelForward()` |  |
| `event keyDown(string key)` | Deprecated: use UserInputService.InputBegan |

Inherited members are listed on [Instance](Instance.md).
