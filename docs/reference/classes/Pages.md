# Pages

An abstract class for pages objects.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| IsFinished | bool | read only | Whether or not the current page is the last page available. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `void AdvanceToNextPageAsync()` | Iterates to the next page in the pages object, if possible. | Yields |
| `Array GetCurrentPage()` | Returns the items on the current page. |  |

Inherited members are listed on [Instance](Instance.md).
