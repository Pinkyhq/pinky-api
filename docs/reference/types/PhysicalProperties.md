# PhysicalProperties

Describes properties that affect the physical behavior of a `BasePart`.

## Constructors

| Signature | Description | Notes |
| --- | --- | --- |
| `PhysicalProperties PhysicalProperties.new(Enum.Material material)` | Uses a material's physical properties or the supplied density, friction, elasticity, and optional weights. |  |
| `PhysicalProperties PhysicalProperties.new(number density, number friction, number elasticity)` | Uses a material's physical properties or the supplied density, friction, elasticity, and optional weights. |  |
| `PhysicalProperties PhysicalProperties.new(number density, number friction, number elasticity, number frictionWeight, number elasticityWeight)` | Uses a material's physical properties or the supplied density, friction, elasticity, and optional weights. |  |

## Properties

| Signature | Description | Notes |
| --- | --- | --- |
| `Number PhysicalProperties.Density` | The mass per unit volume of the part. |  |
| `Number PhysicalProperties.Friction` | The coefficient that resists sliding between surfaces. |  |
| `Number PhysicalProperties.Elasticity` | The coefficient that controls how strongly a part rebounds after a collision. |  |
| `Number PhysicalProperties.FrictionWeight` | The importance of the part's `PhysicalProperties.Friction` property when calculating the friction with the colliding part. |  |
| `Number PhysicalProperties.ElasticityWeight` | The importance of the part's `PhysicalProperties.Elasticity` property when calculating the elasticity with the colliding part. |  |

## Operators

- `==`
