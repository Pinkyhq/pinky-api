# RunService

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Notes |
| --- | --- |
| `void BindToRenderStep(string name, int priority, Function function)` |  |
| `bool IsClient()` |  |
| `bool IsRunMode()` |  |
| `bool IsRunning()` |  |
| `bool IsServer()` |  |
| `bool IsStudio()` |  |
| `void UnbindFromRenderStep(string name)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event Heartbeat(double step)` |  |
| `event RenderStepped(double step)` |  |
| `event Stepped(double time, double step)` |  |

Inherited members are listed on [Instance](Instance.md).
