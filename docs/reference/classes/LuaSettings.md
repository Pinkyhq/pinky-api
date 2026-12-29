# LuaSettings

Stores settings for script scheduling and garbage collection. Changing these values has no effect on
when scripts resume or how Lua reclaims memory.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AreScriptStartsReported | bool | read and write | Whether to report when scripts start. |  |
| DefaultWaitTime | double | read and write | Stores a value but does not affect `wait()`. With no argument, `wait()` pauses for at least 0.03 seconds. |  |
| GcFrequency | int | read and write | Stores a value but does not change garbage collection. |  |
| GcLimit | int | read and write | Stores a value but does not change garbage collection. |  |
| GcPause | int | read and write | Stores a value but does not change garbage collection. |  |
| GcStepMul | int | read and write | Stores a value but does not change garbage collection. |  |
| WaitingThreadsBudget | float | read and write | Stores a value but does not change when waiting scripts resume. |  |

Inherited members are listed on [Instance](Instance.md).
