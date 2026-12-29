# Your first game

Pinky games are made in Pinky's editor and published from it. The editor runs in your browser, inside Pinky
on Playbay. This chapter goes from an empty place to a published game: a part that changes color when a player
touches it.

## Open the editor

Open Pinky on Playbay on a computer and choose **Develop** in the top bar. The page turns into the editor. The editor
needs a mouse or trackpad: on a phone or tablet, Develop says the editor needs a computer and lists the games you have
published. **File > Exit** goes back.

Anyone can build and play in the editor. Publishing needs a signed-in Playbay account.

## Start a place

The start page has **New**, **Open from File** and the places saved in this browser. Choose **New**: the editor opens
`Place1`. In the **Explorer**, expand Workspace to see its Camera, the Terrain and a Baseplate.

## Add a part

On the **HOME** tab, press **Part**. A block appears in the place and is selected. Use **Move**, **Scale** and
**Rotate** to place it, and the **Properties** panel to change it. Set **Anchored** so it stays where you put it.

## Add a script

Scripts that make the game work run in the room, so they go in **ServerScriptService**. In the **Explorer**, right-click
ServerScriptService and choose **Insert Object** > **Script**. The new Script appears under ServerScriptService:
double-click it to open it in its own tab, and replace its text with:

```lua
local part = workspace:WaitForChild("Part")

part.Touched:Connect(function(hit)
	if hit.Parent:FindFirstChild("Humanoid") then
		part.BrickColor = BrickColor.Random()
	end
end)
```

[Scripts and where they run](scripts.md) explains which scripts run in the room and which on players' computers.

## Play

Press **Play** (F5) on the **HOME** tab. Your character appears in the place; walk into the part and it changes color.
Press **Stop** (Shift+F5) to go back to editing. **VIEW > Output** shows what scripts print and the errors they
raise, with the script and line.

## Save

**File > Save** (Ctrl+S) downloads the place as `Place1.pinky` and keeps a copy in this browser's list. Keep the
downloaded file. Each Pinky update starts with an empty list. **Open from File** opens the download as a new
project without the link to your published game.

**Save to File** downloads the same kind of file. **Save to Folder...** downloads the whole project (the place,
its scripts and its own files) as a ZIP archive.

## Publish

**File > Publish to Pinky** (Alt+P) asks for the game's details the first time, with **(Create new game)** chosen:

| Field | What to enter |
|---|---|
| Name | The game's name, up to 80 characters |
| Description | Up to 2,000 characters; the name is used when it is empty |
| Cover Image | A PNG or JPEG picture of at least 1280 by 720 pixels, up to 16 MiB and 16 million pixels. Lists of games show the square in its middle, so keep a title there |
| Cover Description | What the picture shows, for players who cannot see it, up to 200 characters |
| Picture Rights | My own picture, CC0, CC BY 4.0, MIT or Licensed to me; the last three need an Attribution |
| Genre | One of the 15 genres |
| Devices | Computer, Phone and Tablet: at least one. The game does not start on the others |
| Controls | How to play, up to 300 characters |
| Max Players | How many players a room holds |
| Avatar Type | 6-part, 15-part or Player Choice |
| Walk Speed Limit, Jump Power Limit | Optional, from 0 to 1000 |
| Visibility | Private (the default), Unlisted or Public |
| Content warnings | Violence, Strong language, Sexual themes, Flashing lights, Gambling themes |

A place whose scripts do not compile is not published: the editor lists the scripts and lines to fix. A published
place holds at most 32 MiB.

The editor packs the game for you: there is no manifest to write. Playbay then asks you to confirm. A new version still
has to be built, approved and tested, so the editor says that it was sent, but is not published yet.
**File > My Games...** lists your games with their states:

| State | Meaning |
|---|---|
| Waiting to build, Building | Playbay is building the game |
| The build failed | The build stopped; the reason follows |
| Not sent for review | The version was uploaded without being sent to the Pinky team |
| Waiting for review | The version waits for the Pinky team's approval |
| Rejected | The version was not approved; the reason follows |
| Approved (private) | Approved, and kept to you because its visibility is Private |
| Published | Approved and playable |

Playbay's public search shows Public games only; Private and Unlisted games are left out of it. Each account can
have up to 100 Pinky games.

**Publish to Pinky** updates the game linked to this browser project. After opening a downloaded file, choose
your existing game instead of **(Create new game)** to update it. Each new version needs approval and testing.
**Publish to Pinky As...** lets you choose another of your games or create a new one.

Before others can play a game, Playbay needs a clean private test of its newest release. In **File > My Games...**,
press **Test...** on the game's row: Playbay opens a private room of the game in place of the editor. Play a little and
send one chat message (press `/`, type a word, press Enter): moving and clicking alone do not count. A test passes when
the room runs without an error and within Playbay's limits. Open the editor again, and the row reads "Test passed".
Test... is refused while two of your private rooms are open; a room closes 10 minutes after the last action in it. A
game is published once it is approved and its test has passed; if it was approved before the test passed, press **Go
Public**.

Once a version is published, My Games shows the game's address with **Copy Link**. An Unlisted game is played
through that link, which makes it the way to test a game with friends.

When a test or going public runs over a limit, **Details** names the limit, what Playbay measured and what your own
last play test of that version measured. **Server Errors and Warnings** lists what the game's rooms printed.
