# BadgeService

Handles badge award and ownership requests.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `bool AwardBadge(int userId, int badgeId)` | Requests a badge award and returns `false`. | Yields |
| `bool IsDisabled(int badgeId)` | Returns whether a given badge is disabled. | Yields |
| `bool IsLegal(int badgeId)` | Determines if a given badge is associated with the current game. | Yields |
| `bool UserHasBadge(int userId, int badgeId)` | Checks for a badge and returns `false`. | Yields |

Inherited members are listed on [Instance](Instance.md).
