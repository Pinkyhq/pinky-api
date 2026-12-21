# DebugSettings

Stores diagnostic settings. The read-only fields have fixed values. `OsPlatformId` is `2`, other numbers
are `0`, strings are empty and `OsIs64Bit` is `false`. These fields cannot measure game activity or
identify the player's hardware.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| DataModel | int | read only | Describes whether a `DataModel` is actively in memory, as an integer (where 1 = true, and 0 = false). |  |
| ErrorReporting | ErrorReporting | read and write | The policy for reporting errors. |  |
| GfxCard | string | read only | The name of the graphics adapter. |  |
| InstanceCount | int | read only | The number of instances active in the simulation. |  |
| IsFmodProfilingEnabled | bool | read and write | Whether audio profiling is enabled. |  |
| IsScriptStackTracingEnabled | bool | read and write | Whether or not a stacktrace is displayed in the output for an error. |  |
| JobCount | int | read only | Returns the number of internal `DataModel` jobs actively being processed. |  |
| LuaRamLimit | int | read and write | Stores a number. Changing it does not change the [script memory limit](../../guide/limits.md). |  |
| OsIs64Bit | bool | read only | Whether the operating system is 64-bit. |  |
| OsPlatform | string | read only | The operating system family. |  |
| OsPlatformId | int | read only | The numeric identifier of the operating system platform. |  |
| OsVer | string | read only | The operating system version. |  |
| PlayerCount | int | read only | The number of players in the game. |  |
| ReportSoundWarnings | bool | read and write | Whether or not sound warnings should be reported. |  |
| RobloxProductName | string | read only | The application name. |  |
| RobloxVersion | string | read only | The client version string. |  |
| SIMD | string | read only | The processor's support for vector instructions. |  |
| SystemProductName | string | read only | The hardware model reported by the system. |  |
| TickCountPreciseOverride | TickCountSampleMethod | read and write | The stored choice of clock sampling method. |  |
| VideoMemory | int | read only | The amount of graphics memory. |  |

Inherited members are listed on [Instance](Instance.md).
