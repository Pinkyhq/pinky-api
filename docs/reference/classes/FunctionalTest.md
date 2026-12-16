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
| `void Error(string message = "")` | Prints a red failure message to the output and signals test completion. |  |
| `void Failed(string message = "")` | Reports a test failure in the output. |  |
| `void Pass(string message = "")` | Records a successful test result and signals test completion. |  |
| `void Passed(string message = "")` | Records a successful test result and signals test completion. |  |
| `void Warn(string message = "")` | Prints if a condition is true, otherwise prints a warning. |  |

Inherited members are listed on [Instance](Instance.md).
