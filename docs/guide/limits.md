# Limits

The limits a game's scripts run under, in the room and on players' computers alike.

* **Source size**: a script's source is at most 1 MiB. A larger one fails to compile with
  `Script source is too large to compile` and the sizes.
* **Lua memory**: a game's scripts share 384 MiB of Lua memory. An allocation past that raises `not enough memory`,
  and the game carries on.
* **Running time**: a script that runs for too long without yielding stops with `Game script timeout`. Game scripts
  due to resume later in that same step stop too, with `timeout before resuming thread`. The game keeps running, and
  the scripts that were not stopped carry on. Long work belongs in steps with `wait()` between them.
