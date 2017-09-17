## Unit Grouping System

To make certain kinds of mass-operations easier, YARP supports an extended unit group feature.

Each unit/building you create is assigned a 'group number', which is 1 by default. You can use this number to perform commands on all units of that group with ease. The command for this is `grun`:
* `grun <group id> <command>`

For example:
* `grun 1 kill` - Will kill all units in Group 1.
* `grun 10 tint 50 50 50` - Retint all units in Group 10.
* `grun 5 [color green | give neutral]` - Recolor all units in Group 10 and give them to neutral.

To change a unit's group, you use the `group` command.
* `group <group id>`

For example:
* `group 5` - Changes a unit's group number to 5.

To change which group units get assigned to by default, use the `autogroup` command.
* `autogroup <group id>`

For example:
* `autogroup 5` - After this command, all units created by you will be in Group 5. Default is Group 1.