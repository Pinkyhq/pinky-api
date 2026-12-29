# Enums

The global `Enum` holds the [enum types](../index.md#enums). Each type lists the named choices for a property
or argument. For example, [PartType](../enums/PartType.md) is the type for `Part.Shape`, and
`Enum.PartType.Ball` is one of its items.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Array Enum:GetEnums()` | Returns an array of all enum types. |  |
| `Array Enum.PartType:GetEnumItems()` | Returns an array of items in `PartType`. | Works on any enum type. |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `string EnumItem.Name` | The item's name, such as `"Ball"`. | Read only |
| `int EnumItem.Value` | The item's number, such as `0` for `Ball`. | Read only |
| `Enum EnumItem.EnumType` | The type the item belongs to, such as `Enum.PartType`. | Read only |

## Example

Print the name and number of each part shape.

```lua
for _, item in ipairs(Enum.PartType:GetEnumItems()) do
	print(item.Name, item.Value)
end
```
