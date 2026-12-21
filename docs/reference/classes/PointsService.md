# PointsService

Manages points awarded to players.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `Tuple AwardPoints(int userId, int amount)` | Requests a nonzero change to a signed-in player's game and total points from the server. | Yields |
| `int GetAwardablePoints()` | Always returns `2147483647`. | Deprecated |
| `int GetGamePointBalance(int userId)` | Returns the total number of points a player has in the current game. | Yields |
| `int GetPointBalance(int userId)` | Returns the total number of points the given player has across all games. | Yields; Deprecated |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event PointsAwarded(int userId, int pointsAwarded, int userBalanceInGame, int userTotalBalance)` | Fires when the player receives points. |  |

Inherited members are listed on [Instance](Instance.md).
