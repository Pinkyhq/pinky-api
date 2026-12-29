# VehicleSeat

A seat object that can be used to control a vehicle.

Inherits: [BasePart](BasePart.md) › [PVInstance](PVInstance.md) › [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AreHingesDetected | int | read only | Displays how many hinges are detected by the `VehicleSeat`. |  |
| Disabled | bool | read and write | Toggles whether the `VehicleSeat` is active or not. |  |
| HeadsUpDisplay | bool | read and write | If `true`, a UI speed bar will be displayed on screen that tells you what speed the vehicle is moving at. |  |
| MaxSpeed | float | read and write | The maximum speed that can be attained. |  |
| Occupant | Object | read only | The `Humanoid` that is sitting in the seat. |  |
| Steer | int | read and write | The direction of movement, tied to left and right movement inputs. |  |
| SteerFloat | float | read and write | The left-to-right movement float, tied to left and right movement inputs. |  |
| Throttle | int | read and write | The direction of throttle, tied to forward and backward movement inputs. |  |
| ThrottleFloat | float | read and write | The forward-to-reverse throttle float, tied to forward and backward movement inputs. |  |
| Torque | float | read and write | How fast the vehicle will be able to attain `VehicleSeat.MaxSpeed`. |  |
| TurnSpeed | float | read and write | The speed at which the vehicle will turn. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event RemoteCreateSeatWeld(Instance humanoid)` | Requests a weld between the driver and the seat. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event RemoteDestroySeatWeld()` | Requests removal of the weld holding the driver in the seat. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |

Inherited members are listed on [BasePart](BasePart.md), [PVInstance](PVInstance.md), [Instance](Instance.md).
