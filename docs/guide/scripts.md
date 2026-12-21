# Scripts and where they run

A published game runs in two places: the room, Playbay's server for one session of the game, and each player's
computer, the browser tab they play in. Every script runs in one of them, and the two only share what the engine
replicates and what scripts send each other. Scripts are written in Lua 5.1.

## Which scripts run

The following rules apply to scripts with `Disabled` set to `false`.

A **Script** runs in the room when it sits in:

* Workspace (anywhere inside it),
* ServerScriptService,
* a player's PlayerGui or Backpack.

A **LocalScript** runs on a player's computer when it sits in:

* that player's character in Workspace,
* that player's PlayerGui, Backpack or PlayerScripts,
* ReplicatedFirst once it is ready on that player's computer.

Anywhere else, such as ReplicatedStorage, ServerStorage or Lighting, neither kind runs. Scripts in StarterGui,
StarterPack, StarterPlayerScripts and StarterCharacterScripts do not run there either: each player gets copies in
their PlayerGui, Backpack, PlayerScripts and character, and the copies run.

A **ModuleScript** runs when it is first required, on the side that requires it. The room and each player's computer
run their own copy, and every later `require` of it on the same side returns the same value.

## What players receive

Players never receive ServerScriptService or ServerStorage, or anything inside them. A Script elsewhere reaches
players as an object (so LocalScripts inside it still arrive), never with its source or its code. Keep server code
and anything players must not see in ServerScriptService and ServerStorage.

## Filtering

Filtering is always on: `Workspace.FilteringEnabled` reads `true`, and a script that sets it fails with
`Unable to assign property FilteringEnabled. Script write access is restricted`.

Creating a part, changing its color or removing it in a LocalScript changes only that player's copy of the game.
The engine still tells the room how the player's character moves, which animations it plays and which tool
it holds.

To change the game for everyone, a LocalScript asks the room, and a Script in the room makes the change. Put a
RemoteEvent or RemoteFunction where both sides can reach it, usually ReplicatedStorage:

| From | Send | Received by |
|---|---|---|
| A LocalScript | `RemoteEvent:FireServer(...)` | `RemoteEvent.OnServerEvent(player, ...)` in the room |
| A Script | `RemoteEvent:FireClient(player, ...)`, `RemoteEvent:FireAllClients(...)` | `RemoteEvent.OnClientEvent(...)` on the player's computer |
| A LocalScript | `RemoteFunction:InvokeServer(...)` | `RemoteFunction.OnServerInvoke(player, ...)` in the room, whose results return |
| A Script | `RemoteFunction:InvokeClient(player, ...)` | `RemoteFunction.OnClientInvoke(...)` on that player's computer |

The room adds `player` itself, so a Script always knows who sent a request. Everything after it comes from the
player's computer and can be anything: check it before acting on it.

## Code from text

`loadstring` exists, and calling it raises `loadstring() is not available`. A game runs only the scripts it was
published with.

## Data stores

Open data stores in the room. On a player's computer, requests to open a store fail with
`DataStore can't be accessed from client`. Both sides can call `GetRequestBudgetForRequestType` to read the
request budget. The editor's play tests have no access to saved data (see [Services](services.md)).

If a room stops unexpectedly, it starts again from its last checkpoint, at most a few seconds old, and its scripts run
those seconds again. An `UpdateAsync`, `IncrementAsync` or `SetAsync` made in them can then happen twice. For an
action that must happen only once, such as paying out a prize, store an id of the action with the value, and do
nothing in `UpdateAsync` when the id is already there.

## Player data

In the room, use `Player:SaveNumber`, `SaveString`, `SaveBoolean`, `SaveInstance` and the matching `Load` methods
to work with a player's data for this game. LocalScripts cannot use these methods.

* A player's data starts loading when they join. `Player.DataReady` turns true once it has loaded, and
  `WaitForDataReady` waits for that; until then every Save and Load method fails with
  `Data for player not yet loaded, wait for DataReady`. A player whose data cannot be
  read starts with none, and nothing they save in that visit replaces what is stored.
* The room writes the player's nonempty data after `Players.PlayerRemoving` runs. Changes made in that event
  count toward the save.
* Saving `0`, `false` or an empty string removes the key from memory. If this clears the last entry, the room
  skips the write and previously saved data can return on the next visit.
* `Player.DataComplexity` measures the cost of the values in memory. The default limit is 45,000 units.
  **A failed replacement can lose the old value.** The room removes the old entry before checking the new
  cost. If the new value exceeds the limit, the key stays absent and a later save can persist that change.
* A guest starts with no data, and nothing is kept for them.
* The room skips the entire save if the player's data exceeds 65,535 bytes after encoding. Keys and type
  names count toward this limit. An instance is stored as a model, so keep saved instances small.
* In the editor's play tests `DataReady` stays false, so the methods fail. In a separate test each player starts with
  no data, and nothing is kept.

## What a player's computer moves

Each player's computer simulates, and reports to the room:

* its own character, in every state (walking, jumping, climbing, swimming, seated, falling apart),
* the vehicle it drives, with the players seated in it,
* loose parts near its character that the room assigns it.

The room takes these reports and simulates everything else itself, as well as any report it refuses. A Script can
choose who simulates a loose part with `BasePart:SetNetworkOwner(player)` (`nil` for the room) and give the choice
back with `SetNetworkOwnershipAuto()`; these calls work only in the room.

The room checks little beyond that a report is about a body assigned to that player and stays inside the map, and
its own changes win over a report. A modified game client can therefore move its character, or the parts assigned
to it, anywhere in the map. Decide anything that matters, such as damage, scores and what a player owns, in a
Script in the room, and treat a position a player's computer reports as a claim.
