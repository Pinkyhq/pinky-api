# Pinky API

Documentation for making games with Pinky: how a game's scripts, content and services work, and a reference of
every class, property, method, event, data type and Lua library a game's scripts can use. Pinky games are scripted
in Lua 5.1 and published on Playbay.

## Guide

* [Scripts and where they run](docs/guide/scripts.md): which scripts run in the room and on players' computers,
  what players receive, filtering, remote events and functions, data stores, player data, and what a player's
  computer moves.
* [A game's content](docs/guide/content.md): content addresses, adding a game's own images, meshes and sounds, and
  what a game does when a file is missing.
* [Services](docs/guide/services.md): what each service gives a game's scripts on Playbay, and player and place
  numbers.
* [Limits](docs/guide/limits.md): script source size, Lua memory and running time.
* [Importing place and model files](docs/guide/importing.md): opening place and model files from other tools in
  Pinky's editor, the import steps, what comes across, and inserting script files.

## Reference

The [scripting reference](docs/reference/index.md) lists everything a game's scripts can reach: every class, enum
and data type, the Lua libraries and the globals, with each member's signature and a short description. A member's
notes say when it does not work as declared yet, for example a service Playbay does not offer. The pages are
generated from the engine, so they list what scripts reach in the current build. The descriptions are adapted from
the Roblox Creator Documentation under CC BY 4.0 ([NOTICE](NOTICE)).

---

Pinky is not affiliated with or endorsed by Roblox Corporation. Roblox™ is a trademark of Roblox Corporation.
