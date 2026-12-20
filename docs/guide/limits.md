# Limits

The limits a game's scripts run under, in the room and on players' computers alike.

* **Source size**: a script's source is at most 1 MiB. A larger one fails to compile with `Script source is too large
  to compile` and the sizes.
* **Lua memory**: a game's scripts share 384 MiB of Lua memory. An allocation past that raises `not enough memory`,
  and the game carries on.
* **Running time**: a script that runs for too long without yielding stops with `Game script timeout`. Game scripts
  due to resume later in that same step stop too, with `timeout before resuming thread`. The game keeps running, and
  the scripts that were not stopped carry on. Long work belongs in steps with `wait()` between them. In the room,
  calls that work through a long string or table, such as `string.rep`, `table.concat`, `table.sort` or `JSONDecode`,
  count as the time they take.
* **Long strings**: in the room, one string a script builds is at most 8 MiB. `string.rep` fails past that with
  `resulting string too large`, and joining strings with `string length overflow`.
* **Table keys from players**: a remote event or function whose table has many keys made to slow the room down is
  refused, and so is such a text given to `JSONDecode`. Ordinary keys never are.
