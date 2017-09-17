Here you will find every command available in YARP, along with various supplementary material related to the commands.

Non-optional arguments are specified like this: `<arg>`

Optional arguments are specified like this: `(arg)`

## Player Color Options

When targeting another player in a command, these are the usable player color names:

`red, blue, cyan, teal, purple, yellow, orange, green, pink, gray, grey, light blue, lightblue, lb, dark green, darkgreen, dg, brown, black, neutral, passive, hostile`

## General Commands

* `alias <alias> <expansion>` Defines an alias with the given name and expansion. [[More...|Command Handling#aliases]]
* `macro <macro> <expansion>` Defines a macro with the given name and expansion. [[More...|Command Handling#macros]]
* `unalias <alias>` Removes an alias with the given name.
* `unmacro <macro>` Removes a macro with the given name.
* `thread stopall` Prevents all currently waiting commands from executing further. [[More...|Command Handling#selection-tracking]]
* `wait <number>` Waits a specified number of seconds before running the next command. Example:
    * `color black | wait 1 | give neutral` This will change a unit's color to black, wait a second, and then give it to neutral. This works even if you change your selection during the wait time, as it remembers your selection at the moment you use the command.
* `repeat <times> <command>` Repeats the specified command a number of times. If you want to repeat multiple commands, you have to enclose them in square brackets. Examples:
    * `repeat 10 movex 10` Runs `movex 10` 10 times.
    * `repeat 10 [movex 10 | movey 10]` Runs `[movex 10 | movey 10]` 10 times.
* `seq <times> <delay> <command>` Similiar to `repeat`, but it waits the specified number of seconds between each command. Examples:
    * `seq 72 0.1 fd 5` Makes the unit spin 360 degrees over 7.2 seconds.
    * `seq 72 0.1 [fd 5 | movex 5]` Makes the unit spin 360 degrees and slowly move to the right for 7.2 seconds.

## Terrain Commands

* `height <number>` Changes the magnitude of the heighting utilities found in the Spawner.
* `removedeforms (who)` If the argument is omitted, then removes all heighting deformations that you created. If you are an admin, then you can use this command to remove the heighting deformations created by someone else.
* `terrain <tile ID>` Changes the current tile brush.

## Camera Commands

* `cam dist <number>` Changes the camera zoom.
* `cam fov <number>` Changes the camera field of view.
* `cam roll <number>` Changes the camera roll.
* `cam aoa <number>` Changes the camera angle of attack.
* `cam rot <number>` Changes the camera rotation.
* `cam farz <number>` Changes the camera far z value.
* `cam <param> reset` Resets the specified parameter to it's default value. Does not work with `dist` or `farz`.

## Chat and Log Commands

* `log ooc` Displays the OOC log panel.
* `log ic` Displays the IC log panel.
* `log cmd` Displays the command log panel.
* `log scroll <number>` Allows you to scroll backwards in the logs. Higher numbers mean further back in the logs.
* `log hide` Hides the log panel.
* `ooc` or `.` Sends a message to the OOC chat. If using the `.` syntax, you don't have to put a space after it when you type the command, i.e. these are equivalent:
    * `ooc some message`
    * `.some message`
* `ic <name> <message>` Sends a message to the IC chat with the specified name. Examples:
    * `ic [Officer] This is a message` This will show up in the chat as "[IC] Officer This is a message". Due to the way YARP parses commands, the square brackets will be consumed and will not show up in this example.
    * `ic [[Officer]] This is a message` This will show up in the chat as "[IC] [Officer] This is a message". This is the proper way to use square brackets with this command.
* `setname <symbols> <name>` Designates symbols as a "name", which allows you to use these symbols to speak in IC chat as the name you have set. Similiar to `setname` in SotDRP/RoTRP, but you have to put spaces inbetween arguments. Examples:
    * `setname ) Someone`
    * `)some text` This will show up in the chat as "[IC] Someone text".
    * `setname #1 [Character #1]`
    * `#1text` This will show up in the chat as "[IC] [Character #1] text".
    * _note: internally, this command simply defines a macro: `macro <symbols> say [<name>]`_
* `setunitname <name>` Sets the names of the units you have currently selected.
* `say` or `;` Sends a message to the IC chat with the names of the units you have currently selected.
* `clear` Clears all game messages on the screen (including IC/OOC chat).
* `roll` Rolls a number between 1 and 20.
* `roll <max>` Rolls a number between 1 and `max`.
* `roll <min> <max>` Rolls a number between `min` and `max`.

## Region Commands

* `region` Creates a new region under your spawner.
* `save <filename>` Saves the units, terrain and height deformations inside the selected region to a file, so that you can later load it in another game.
* `fog <start> <end> <r> <g> <b>` Changes the fog settings of the selected region.
* `lighting <lighting value>` Changes the lighting settings of the selected region.
* `weather <weather value>` Changes the weather settings of the selected region. Only one weather setting is allowed per region.
* `run <command>` Runs the specified command on all units in the selected region.

## Unit Commands

* `spawn (amount) <unit name or id>` Spawns an amount of units under your spawner. If you want to spawn a unit by it's integer id, then you have to prefix the id with an underscore. Examples:
    * `spawn 01 peasant` RoTRP style.
    * `spawn 1 peasant` 
    * `spawn 24 peasant`
    * `spawn peasant` Also works.
    * `spawn _hpea` Spawning a unit by it's id (hpea for peasant).
* `clone` Clones all the units in your selection and spawns them under your spawner. Copies facing, size, color, tint, life, mana, speed, anim speed, fly height. Doesn't copy abilities.
* `remove [who]` If the `[who]` argument is omitted, then removes all units in your selection that you have access to. If the argument is the word `me`, then all your units removed. If you are the host or a promoted player, then you can also use a player color to remove all units owned by another player. Examples:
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
* `tint (r) (g) (b) (t)` Changes the coloring of the units in your selection to the specified RGBT values. Any omitted values will default to 0. 
* `color <color>` Changes the player color of the units in your selection to the specified player color value.
* `aspeed <number>` Changes the animation speed of the units in your selection to the specified value. Default value is 100. Accepts negative values.
* `buff` Purges buffs off of the units in your selection.
* `cd` Resets the cooldowns on the units in your selection.
* `play <animation name> (repeat times)` Plays an animation on the units in your selection. If `[repeat times]` is specified, the animation will be repeated this many times. If the animation consists of several words, you have to enclose it in square brackets. Examples:
    * `play attack` Plays the attack animation of the unit once.
    * `play attack 1000` Plays the attack animation of the unit 1000 times.
    * `play [stand alternate]` Plays the stand alternate animation of the unit once.
* `fly <number>` Changes the fly height of the units in your selection to the specified value.
* `flyd <number>` Adjusts the fly height of the units in your selection by the specified value. Similiar to `sized` and `fd`.
* `path <on/off>` Enables or disables pathing for units in your selection.
* `step <command>` --placeholder--
* `global <target> <command>` Runs a command on all units of the targeted player, provided you have access to the player's units. Accepts "me" as an argument.
* `life <number>` Changes the HP of the units in your selection to the specified value.
* `mana <number>` Changes the MP of the units in your selection to the specified value.
* `ability <add/remove> <ability ID>` Adds or removes the ability with the specified ID from the units in your selection. Example:
    * `ability add Avul` Adds invulnerability to the units.
    * `ability remove Avul` Removes invulnerability from the units.
* `grun <command>` Runs a specified command on a unit 'group'. [[More...|Unit Group System]]
* `group <number>` Changes a unit's 'group' number. [[More...|Unit Group System]]
* `autogroup <number>` Changes the group number assigned to newly created units.  [[More...|Unit Group System]]
* `autocmd <command>` Runs a specified command on each newly created unit. 