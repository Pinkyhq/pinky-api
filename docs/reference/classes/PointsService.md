# PointsService

Manages points awarded to players.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple AwardPoints(int userId, int amount)` | Attempts to award the user with the specified `Player.UserId` the specified number of points. | Yields |
| `int GetAwardablePoints()` | Returns the number of points the current game has available to award to players. | Deprecated |
| `int GetGamePointBalance(int userId)` | Returns the total number of points a player has in the current game. | Yields |
| `int GetPointBalance(int userId)` | Returns the total number of points the given player has across all games. | Yields; Deprecated |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event PointsAwarded(int userId, int pointsAwarded, int userBalanceInGame, int userTotalBalance)` | Fires when the player receives points. |  |

Inherited members are listed on [Instance](Instance.md).
