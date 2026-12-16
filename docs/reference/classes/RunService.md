# RunService

Coordinates script callbacks with simulation and rendering.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void BindToRenderStep(string name, int priority, Function function)` | Registers a named function to run at the specified priority before rendering each frame. |  |
| `bool IsClient()` | Returns whether the current environment is running on the client. |  |
| `bool IsRunMode()` | Returns whether a run test is in progress. |  |
| `bool IsRunning()` | Returns whether the game is running. |  |
| `bool IsServer()` | Returns whether the current environment is running on the server. |  |
| `bool IsStudio()` | Returns whether the game is running in the editor. |  |
| `void UnbindFromRenderStep(string name)` | Unbinds a function that was bound to the render loop using `RunService.BindToRenderStep`. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Heartbeat(double step)` | Fires every frame, after the physics simulation has completed. |  |
| `event RenderStepped(double step)` | Fires every frame, prior to the frame being rendered. |  |
| `event Stepped(double time, double step)` | Fires every frame, prior to the physics simulation. |  |

Inherited members are listed on [Instance](Instance.md).
