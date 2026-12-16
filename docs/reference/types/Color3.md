# Color3

A color value comprised of red, green, and blue components.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `Color3 Color3.new(r, g, b)` | Returns a `Color3` with the given red, green, and blue values. |  |
| `Color3 Color3.fromRGB(r, g, b)` | Returns a `Color3` from given components within the range of 0 to 255. |  |
| `Number, Number, Number Color3.toHSV(Color3)` | Returns the hue, saturation, and value of a `Color3`. |  |
| `Color3 Color3.fromHSV(h, s, v)` | Returns a `Color3` from the given hue, saturation, and value components. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `Number Color3.r` | The red value of the color. |  |
| `Number Color3.g` | The green value of the color. |  |
| `Number Color3.b` | The blue value of the color. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Color3 Color3:lerp(Color3, number alpha)` | Returns a `Color3` interpolated between two colors. | Also `Lerp` |

## Operators

- `==`
