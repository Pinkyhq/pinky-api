# ReflectionMetadataItem

The base class for information about classes, members, enums, and enum items.

Inherits: [Instance](Instance.md)

Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| Browsable | bool | read and write | Whether the item appears in the editor's browser. |  |
| ClassCategory | string | read and write | Describes the category of this class. |  |
| Deprecated | bool | read and write | Whether the item carries a deprecation notice. |  |
| EditingDisabled | bool | read and write | Toggles whether this property can be edited from the Properties window. |  |
| IsBackend | bool | read and write | Vague value for showing if this depends on backend stuff. |  |
| UIMaximum | double | read and write | The maximum value of this property. |  |
| UIMinimum | double | read and write | The minimum value of this property. |  |
| UINumTicks | double | read and write | The number of potential values the property's slider bar can be set to, `ReflectionMetadataItem.UIMinimum` and `ReflectionMetadataItem.UIMaximum`. |  |
| summary | string | read and write | A short description of the item. |  |

Inherited members are listed on [Instance](Instance.md).
