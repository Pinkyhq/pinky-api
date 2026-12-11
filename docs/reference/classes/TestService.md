# TestService

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| AutoRuns | bool | read and write |  |
| Description | string | read and write |  |
| ErrorCount | int | read and write |  |
| Is30FpsThrottleEnabled | bool | read and write |  |
| IsPhysicsEnvironmentalThrottled | bool | read and write |  |
| IsSleepAllowed | bool | read and write |  |
| NumberOfPlayers | int | read and write |  |
| SimulateSecondsLag | double | read and write |  |
| TestCount | int | read and write |  |
| Timeout | double | read and write |  |
| WarnCount | int | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `void Check(bool condition, string description, Instance source, int line)` |  |
| `void Checkpoint(string text, Instance source, int line)` |  |
| `void Done()` |  |
| `void Error(string description, Instance source, int line)` |  |
| `void Fail(string description, Instance source, int line)` |  |
| `void Message(string text, Instance source, int line)` |  |
| `void Require(bool condition, string description, Instance source, int line)` |  |
| `void Warn(bool condition, string description, Instance source, int line)` |  |

## Events

| Signature | Notes |
| --- | --- |
| `event ServerCollectConditionalResult(bool condition, string text, Instance script, int line)` | Not built yet |
| `event ServerCollectResult(string text, Instance script, int line)` | Not built yet |

Inherited members are listed on [Instance](Instance.md).
