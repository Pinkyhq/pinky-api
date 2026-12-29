# StarterPlayerScripts

A container for objects to be copied to a `Player`'s `PlayerScripts` when they join a game.

Inherits: [Instance](Instance.md)

## Events

| Signature | Description | Notes |
| --- | --- | --- |
| `event ConfirmDefaultScripts(int root)` | Signals confirmation of the default player scripts. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |
| `event RequestDefaultScripts(Instance root)` | Requests the default player scripts. | Not available to game scripts. `Connect` returns a disconnected connection and `Wait` never resumes. |

Inherited members are listed on [Instance](Instance.md).
