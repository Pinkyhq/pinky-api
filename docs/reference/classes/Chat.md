# Chat

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Notes |
| --- | --- | --- | --- |
| LoadDefaultChat | bool | read and write |  |

## Functions

| Signature | Notes |
| --- | --- |
| `bool CanUserChatAsync(int userId)` | Yields |
| `bool CanUsersChatAsync(int userIdFrom, int userIdTo)` | Yields |
| `void Chat(Instance partOrCharacter, string message, ChatColor color)` |  |
| `string FilterStringAsync(string stringToFilter, Instance playerFrom, Instance playerTo)` | Yields |
| `string FilterStringForBroadcast(string stringToFilter, Instance playerFrom)` | Yields |
| `string FilterStringForPlayerAsync(string stringToFilter, Instance playerToFilterFor)` | Yields; Deprecated: use FilterStringAsync |

## Events

| Signature | Notes |
| --- | --- |
| `event Chatted(Instance part, string message, ChatColor color)` |  |

Inherited members are listed on [Instance](Instance.md).
