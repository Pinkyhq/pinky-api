# LuaSettings

Stores settings for script scheduling and garbage collection. Changing these values has no effect on
when scripts resume or how Lua reclaims memory.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AreScriptStartsReported | bool | read and write | Whether to report when scripts start. |  |
| DefaultWaitTime | double | read and write | The default delay for a call to `wait`. |  |
| GcFrequency | int | read and write | How often the garbage collector runs. |  |
| GcLimit | int | read and write | The limit used to schedule garbage collection. |  |
| GcPause | int | read and write | Controls how much memory can grow between collection cycles. |  |
| GcStepMul | int | read and write | Controls how much work the collector performs at each step. |  |
| WaitingThreadsBudget | float | read and write | The time budget for resuming waiting scripts. |  |

Inherited members are listed on [Instance](Instance.md).
