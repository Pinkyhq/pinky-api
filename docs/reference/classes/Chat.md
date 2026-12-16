# Chat

Provides chat functions and holds the scripts used by the chat system.

Inherits: [Instance](Instance.md)

Service · Not creatable

## Properties

| Name | Type | Scripts | Description | Notes |
| --- | --- | --- | --- | --- |
| LoadDefaultChat | bool | read and write | Toggles whether the default chat framework should be automatically loaded when the game runs. |  |

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `bool CanUserChatAsync(int userId)` | Checks whether the specified user can chat. | Yields |
| `bool CanUsersChatAsync(int userIdFrom, int userIdTo)` | Checks whether two users can chat with each other. | Yields |
| `void Chat(Instance partOrCharacter, string message, ChatColor color)` | Fires the `Chat.Chatted` event with the parameters specified in this method. |  |
| `string FilterStringAsync(string stringToFilter, Instance playerFrom, Instance playerTo)` | Filters a message from one player for delivery to another. | Yields |
| `string FilterStringForBroadcast(string stringToFilter, Instance playerFrom)` | Filters a player's message for all recipients. | Yields |
| `string FilterStringForPlayerAsync(string stringToFilter, Instance playerToFilterFor)` | Requests a filtered copy of a message for one recipient. | Yields; Deprecated: use FilterStringAsync |

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event Chatted(Instance part, string message, ChatColor color)` | Fires when `Chat.Chat` is called. |  |

Inherited members are listed on [Instance](Instance.md).
