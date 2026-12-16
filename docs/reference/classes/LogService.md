# LogService

Provides access to the output log and notifications of messages.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Array GetLogHistory()` | Returns a table of tables, each with the message string, message type, and timestamp of a message that the client displays in the Output window. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event MessageOut(string message, MessageType messageType)` | Fires when a message is written to the output. |  |

Inherited members are listed on [Instance](Instance.md).
