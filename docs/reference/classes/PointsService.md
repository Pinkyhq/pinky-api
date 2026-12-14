# PointsService

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Notes |
| --- | --- |
| `Tuple AwardPoints(int userId, int amount)` | Yields |
| `int GetAwardablePoints()` | Deprecated |
| `int GetGamePointBalance(int userId)` | Yields |
| `int GetPointBalance(int userId)` | Yields; Deprecated |

## Events

| Signature | Notes |
| --- | --- |
| `event PointsAwarded(int userId, int pointsAwarded, int userBalanceInGame, int userTotalBalance)` |  |

Inherited members are listed on [Instance](Instance.md).
