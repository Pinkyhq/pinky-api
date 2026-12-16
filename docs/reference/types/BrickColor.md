# BrickColor

A data type that provides a predefined list of named colors.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `BrickColor BrickColor.new(number value)` | Selects a palette color by number, name, or color components. | Also `New` |
| `BrickColor BrickColor.new(string name)` | Selects a palette color by number, name, or color components. |  |
| `BrickColor BrickColor.new(Color3 color)` | Selects a palette color by number, name, or color components. |  |
| `BrickColor BrickColor.new(number r, number g, number b)` | Selects a palette color by number, name, or color components. |  |
| `BrickColor BrickColor.palette(val)` | Constructs a `BrickColor` from its palette index. |  |
| `BrickColor BrickColor.Random()` | Returns a random `BrickColor`. | Also `random` |
| `BrickColor BrickColor.White()` | Returns the "White" `BrickColor`. |  |
| `BrickColor BrickColor.Gray()` | Returns the "Medium stone gray" `BrickColor`. |  |
| `BrickColor BrickColor.DarkGray()` | Returns the "Dark stone gray" `BrickColor`. |  |
| `BrickColor BrickColor.Black()` | Returns the "Black" `BrickColor`. |  |
| `BrickColor BrickColor.Red()` | Returns the "Bright red" `BrickColor`. |  |
| `BrickColor BrickColor.Yellow()` | Returns the "Bright yellow" `BrickColor`. |  |
| `BrickColor BrickColor.Green()` | Returns the "Dark green" `BrickColor`. |  |
| `BrickColor BrickColor.Blue()` | Returns the "Bright blue" `BrickColor`. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `Number BrickColor.Number` | The unique number that identifies the `BrickColor`. | Also `number` |
| `String BrickColor.Name` | The name associated with the `BrickColor`. | Also `name` |
| `Color3 BrickColor.Color` | The `Color3` associated with the `BrickColor`. |  |
| `Number BrickColor.r` | The red component of the `BrickColor` (between 0 and 1). |  |
| `Number BrickColor.g` | The green component of the `BrickColor` (between 0 and 1). |  |
| `Number BrickColor.b` | The blue component of the `BrickColor` (between 0 and 1). |  |

## Operators

- `==`
