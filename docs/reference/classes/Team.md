# Team

A group of players on the same side in a game.

Inherits: [Instance](Instance.md)

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| AutoAssignable | bool | read and write | Whether players joining the game can be assigned to this team automatically. |  |
| AutoColorCharacters | bool | read and write | The setting for applying team colors to characters. | Deprecated |
| Score | int | read and write | An integer score associated with the team. | Deprecated |
| TeamColor | BrickColor | read and write | This property sets the color of the `Team`. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Objects GetPlayers()` | Lists the players assigned to this team. |  |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event PlayerAdded(Instance player)` | Fires whenever a `Player` is assigned to the `Team`. | Not built yet |
| `event PlayerRemoved(Instance player)` | Fires whenever a `Player` is removed from a `Team`. | Not built yet |

Inherited members are listed on [Instance](Instance.md).
