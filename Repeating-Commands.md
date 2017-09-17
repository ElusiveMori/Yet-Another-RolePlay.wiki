## Intro

There are some commands in YARP that repeat other commands in certain ways. They can be used in building to achieve something which is extremely tedious to do otherwise.

## Repeat
Simplest repeating command is `repeat`:
* `repeat <times> <command>` - Repeats a command a specified number of times.

Example:
* `repeat 12 clone` - Creates 12 clones of the selected unit under your spawner.
* `repeat 30 fd 10` - Repeats the `fd 10` command 30 times, which is the same as `fd 300`.

Not very useful except in a certain number of scenarios.

## Step
The step command is much more interesting. When used on a group of units, it runs the specified command 0 times on the first unit, 1 time on the second unit, 2 times on the third unit, and so on. This allows you to very easily stack or tile units.
* `step <command>`

For example:
* `step flyd 100` - When used on a selection of buildings in the same spot, it will stack them on each other.

This command is especially useful with other commands that perform 'relative' operations. These are:
* `flyd <number>` - Raises/lowers a unit by the specified amount, relative to current height.
* `sized <number>` - Changes a unit's size by the specified amount, relative to current size.
* `movex/movey <number>` or `move <x> <y>` - Moves a unit on the x or y axis by the specified amount.
* `fd <number>` - Rotates a unit by the specified number of degrees, relative to current facing.

## Sequence
The sequence command takes a command and repeats with timed intervals between each invocation. It allows you to create lasting effects over time.
* `seq <number of repetitions> <delay> <command>`

For example:
* `seq 1000 0.125 fd 5` - Makes a unit spin each 1/8th of a second for a 1000 times.