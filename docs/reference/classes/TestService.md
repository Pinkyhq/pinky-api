# TestService

Records test messages, checks, errors and warnings.

Inherits: [Instance](Instance.md)

Service

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoRuns | bool | read and write | The stored preference for starting tests automatically. Setting it does not start a test. |  |
| Description | string | read and write | A description of what the test checks. |  |
| ErrorCount | int | read and write | The number of errors reported during the run. |  |
| Is30FpsThrottleEnabled | bool | read and write | Whether the test limits execution to 30 frames per second. |  |
| IsPhysicsEnvironmentalThrottled | bool | read and write | Whether the test allows environmental physics throttling. |  |
| IsSleepAllowed | bool | read and write | Whether the test permits physics bodies to sleep. |  |
| NumberOfPlayers | int | read and write | The number of players requested for the test. |  |
| SimulateSecondsLag | double | read and write | The requested delay in seconds. Changing this value does not delay network traffic. |  |
| TestCount | int | read and write | The number of tests recorded. |  |
| Timeout | double | read and write | The time in seconds allowed for the test run. |  |
| WarnCount | int | read and write | The number of warnings recorded. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Check(bool condition, string description, Instance source, int line)` | Records a check and reports an error if the condition is false. |  |
| `void Checkpoint(string text, Instance source, int line)` | Records a message marking progress through a test. |  |
| `void Done()` | Returns without ending the run. | Does nothing |
| `void Error(string description, Instance source, int line)` | Reports a test error. |  |
| `void Fail(string description, Instance source, int line)` | Records an error with a `fatal` prefix. Execution continues. |  |
| `void Message(string text, Instance source, int line)` | Records a test message with its source and line number. |  |
| `void Require(bool condition, string description, Instance source, int line)` | Records an error with a `fatal` prefix if the condition is false. Execution continues. |  |
| `void Warn(bool condition, string description, Instance source, int line)` | Reports a warning if the condition is false. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ServerCollectConditionalResult(bool condition, string text, Instance script, int line)` | Sends the server a condition and its test message. | Not built yet |
| `event ServerCollectResult(string text, Instance script, int line)` | Sends the server a test message and its location. | Not built yet |

Inherited members are listed on [Instance](Instance.md).
