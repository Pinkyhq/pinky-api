# Pinky API

Documentation for making games with Pinky: how a game's scripts, content and services work in the editor and on
Playbay, and a reference of every class, property, method, event, data type and Lua library a game's scripts can use.
Pinky games are scripted in Lua 5.1 and published on Playbay.
All pages are Markdown files. You can read them directly without building anything.

## Quick start

1. Make [your first game](docs/guide/first-game.md) in the editor, from an empty place to a published game.
2. Read [Scripts and where they run](docs/guide/scripts.md) to choose a script type and where to put it.
3. Look up [Part](docs/reference/classes/Part.md). Its own table lists `Shape`. Follow the link to
   [BasePart](docs/reference/classes/BasePart.md) for inherited properties such as `Size`.
4. Check the **Scripts** column for read and write access and **Notes** for restrictions.

## Guide

* [Your first game](docs/guide/first-game.md): opening the editor, a part and a script, playing, saving, publishing,
  the private test and going public.
* [Scripts and where they run](docs/guide/scripts.md): which scripts run in the room and on players' computers,
  what players receive, filtering, remote events and functions, data stores, player data, and what a player's
  computer moves.
* [A game's content](docs/guide/content.md): content addresses, adding a game's own images, meshes and sounds, and
  what a game does when a file is missing.
* [Services](docs/guide/services.md): what each service gives a game's scripts on Playbay, and player and place
  numbers.
* [Teleports](docs/guide/teleports.md): moving players between places and servers, reserved servers, and data that
  travels with a player.
* [Limits](docs/guide/limits.md): script source size, Lua memory and running time.
* [Importing place and model files](docs/guide/importing.md): opening place and model files from other tools in
  Pinky's editor, the import steps, what comes across, and inserting script files.

## Reference

The [scripting reference](docs/reference/index.md) lists classes, enums, data types, Lua libraries and globals.
Class pages also include properties visible only in the editor. The descriptions are adapted from
the Roblox Creator Documentation under CC BY 4.0 ([NOTICE](NOTICE)).

---

Pinky is not affiliated with or endorsed by Roblox Corporation. Roblox™ is a trademark of Roblox Corporation.
