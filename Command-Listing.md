# Command Listing
Here you will find every command available in YARP, along with various supplmentary material related to the commands.

Non-optional arguments are specified like this: `\<arg\>`

Optional arguments are specified like this: `[arg]`

## Player Color Options

When targeting another player in a command, these are the usable player color names:

`red, blue, cyan, teal, purple, yellow, orange, green, pink, gray, grey, light blue, lightblue, lb, dark green, darkgreen, dg, brown, black, neutral, passive, hostile`

## Unit Commands
* `remove [who]` If the `[who]` argument is omitted, then removes all units in your selection that you have access to. If the argument is the word `me`, then all your units removed. If you are the host or a promoted player, then you can also use a player color to remove all of someone's units. Examples:
    * `remove`
    * `remove me`
    * `remove teal`
    * `remove neutral` _Note: if you try this as a non-admin, this will remove all neutral units spawned by you. If you try this is an admin, this will simply remove all neutral units._
* `give <who>` Gives all units in your selection that you have access to to the specified player. The `<who>` argument should either be a player color, or the word `me`. This command can be used to reclaim neutral units, if they were spawned by you. Examples:
    * `give me`
    * `give neutral`
    * `give red`
* `givef <who>` An admin version of the `give` command, which allows you to forcefully take units away from other players.
* `kill` Kills the units in your selection.
* `explode` Explodes the units in your selection.
* `size <number>` Resizes the units in your selection. Default size is 100.
* `sized <number>` Modifies the size of the units in your selection relative to their current size. If a unit's size is 120, and you use `sized 20` on it, it's size will become 140. Accepts negative values.
* `fa <number>` Changes the direction the units in your selection are facing. Accepts negative values.
* `fd <number>` Changes the direction the units in your selection are facing relative to their current direction. If a unit's facing is 270 degrees, and you use `fd 45` on it, it's facing will become 315 degrees. Accepts negative values.
* `fr` Changes the direction the units in your selection are facing to a random angle.
* `movex <number>` Moves the units in your selection along the world X axis. Positive values move the units to the right, negative values move the units to the left.
* `movey <number>` Moves the units in your selection along the world Y axis. Positive values move the units up, negative values move the units down.
* `move <x> <y>` Moves the units in your selection along the X and Y axes at once.
* `movea <angle> <number>` Moves the units in your selection in a certain direction, specified by `<angle>`, by `<number>` units.
* `posx <number>` Changes the X coordinate of the units in your selection. Unlike `movex`, this doesn't move the units relative to their current position, but rather changes their absolute position on the map.
* `posy <number>` Changes the Y coordinate of the units in your selection.
* `pos <x> <y>` Changes both the X and Y coordinates of the units in your selection. Example:
    * `pos 0 0` This will move the units in your selection to the center of the map, regardless of where they are.