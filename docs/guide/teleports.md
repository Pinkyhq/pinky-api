# Teleports

`TeleportService` moves players between places. On Playbay a place is a published Pinky game, named by its place ID,
and each running copy of it is a server.

## Send a player to another place

A server script can move any player in the server. A LocalScript can move its own player.

```lua
local TeleportService = game:GetService("TeleportService")
local LOBBY = 1234 -- the place ID of another game

workspace.Door.Touched:Connect(function(part)
	local player = game.Players:GetPlayerFromCharacter(part.Parent)
	if player then
		TeleportService:Teleport(LOBBY, player)
	end
end)
```

`TeleportToSpawnByName` also names the `SpawnLocation` where the player appears. That spawn has to be open to them:
neutral, or of their team. `TeleportToPlaceInstance` goes to one server, named by its `game.JobId`.

## Know what happened

The teleport functions return before the player leaves. `Player.OnTeleport` tells how it goes:

```lua
player.OnTeleport:Connect(function(state, placeId)
	if state == Enum.TeleportState.Failed then
		print("Could not reach place " .. placeId)
	end
end)
```

A failed attempt is tried again up to five times before `Failed` is reported, which takes about four seconds. The
server's log says why. A player makes one teleport at a time: another one started meanwhile is ignored without a message.

## Reserved servers

A reserved server is a private copy of a place that only the players you send can enter, for a match or a party.

```lua
local code = TeleportService:ReserveServer(ARENA)
TeleportService:TeleportToPrivateServer(ARENA, code, {playerOne, playerTwo})
```

Both functions work in server scripts only. Keep the code to send more players to the same server later, for example
in a data store.

## Send data and a loading screen

Every teleport function takes a table and a `ScreenGui` for the player to take along. In the destination, a LocalScript
in `ReplicatedFirst` receives them:

```lua
local TeleportService = game:GetService("TeleportService")
TeleportService.LocalPlayerArrivedFromTeleport:Connect(function(screen, data)
	if screen then
		script.Parent:RemoveDefaultLoadingScreen()
		screen.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
	end
end)
```

`TeleportService:GetLocalPlayerTeleportData()` returns the data at any later time. Once the player starts another teleport
it returns the data of that one, even if the teleport fails.

The screen you pass is handed over at the destination. To cover the way out as well, show it before you leave:

```lua
local TeleportService = game:GetService("TeleportService")
local LOBBY = 1234 -- the place ID of another game
local player = game.Players.LocalPlayer
local screen = script.Parent -- a ScreenGui with its Enabled off

player.OnTeleport:Connect(function(state)
	if state == Enum.TeleportState.Failed then
		screen.Enabled = false
	end
end)
screen.Enabled = true
TeleportService:Teleport(LOBBY, player, {coins = 25}, screen)
```

A `ScreenGui` starts below the top bar. A frame that covers the whole picture is 36 pixels taller and starts at -36. Set
the `DisplayOrder` of the screen higher than that of your other interface.

**Do not trust this data on the server.** It travels with the player's computer, and so does the name of the spawn, so a
cheater can change both. Keep coins, items and progress in a data store instead.

## Limits

* The destination is a published Pinky game. Any other place ID fails.
* Data, loading screen and spawn name together are at most 3,048 bytes. Data that does not fit raises an error before the
  player leaves. A screen that does not fit is left behind with a warning, and so are the scripts inside a screen.
* Data holds strings, numbers, booleans and tables of them, never objects.
* `LocalPlayerArrivedFromTeleport` hands over the screen and data only between places of the same creator.
* You can reserve servers only for your own places, and a code works only in your own games. It stops working 24 hours after
  it was last used. Each place can have up to 100 reserved servers at a time.
* Players let into a reserved server have 60 seconds to go there, while they stay in the server that sent them.
* `GetPlayerPlaceInstanceAsync` finds only players in the same server.
* A server lets a player start five teleports in a row, then one every three seconds.
* Teleports do not work in the editor's play tests.
