# FunctionalTest

A container for automated tests.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Description | string | read and write | The description of the `FunctionalTest`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void Error(string message = "")` | Records a failed check and reports the error in Output. |  |
| `void Failed(string message = "")` | Reports a test failure in the output. |  |
| `void Pass(string message = "")` | Records a successful check. |  |
| `void Passed(string message = "")` | Records a successful check. |  |
| `void Warn(string message = "")` | Records a warning and writes the message to Output. |  |

Inherited members are listed on [Instance](Instance.md).
