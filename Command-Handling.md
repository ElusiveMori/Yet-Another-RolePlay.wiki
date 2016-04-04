## Selection Tracking

YARP tracks your selection at the moment you type your command. This is used with the `wait` and `seq` commands, which means that even if you change your selection while the command is "sleeping", it will still work as expected, and run the commands with the proper selection.

For example, if you have 6 peons selected, and you run the command `size 50 | wait 5 | size 200`, then the moment you send the command, the peons will have their size set to 50. If you change your selection during the 5 second wait time, for example, to a footman, then after 5 seconds pass, __the 6 peons__ will have their size set to 200, __even though you don't have them selected anymore__.

## Command Splitting

YARP allows you to put several commands into a single chat message. The way to do this is by using the pipe `|` symbol to separate individual commands.

* `ability add Avul | give neutral` This will make a unit invulnerable and then give it to neutral in a single chat message.

When a command in YARP asks you to specify another command as it's argument, you can just as well specify several, but you have to put the several commands into square brackets. For example, the `repeat` command has the following syntax: `repeat <times> <command>`. If you only need to specify a single command, you can use `repeat 10 somecommand`, but if you want to specify several commands, you can use `repeat 10 [somecommand1 | somecommand2 | somecommand3]`.

## Aliases

* `alias <alias> <expansion>`

Aliases are a way to create new commands out of existing ones. Once you create an alias, you can use it just like any other command. Best shown with examples:

* `alias rem remove` This will create a new alias `rem` which resolves to the command `remove`.
* `rem` The alias will expand into the command `remove`.

You can specify multiple commands for an alias expansion.

* `alias gn [color black | give neutral]`
* `gn` This will expand into `color black | give neutral`, coloring the unit black and giving it to neutral.

You don't have to specify all command arguments in an alias expansion.

* `alias aa ability add`
* `alias ar ability remove`
* `aa Avul` This resolves to `ability add Avul`
* `ar Avul` This resolves to `ability remove Avul`

Since aliases are executed just like commands, aliases can use other aliases.

* `alias gn give neutral`
* `alias cb color black`
* `alias invul ability add Avul`
* `alias final [gn | cb | invul]`

You can remove an alias using the `unalias` command.

* `unalias final`

## Macros

One limitation of aliases is that they need a space after them to be recognized. For example:

* `alias myalias ooc`
* `myalias My Message` This syntax is valid.
* `myaliasMy Message` This syntax is invalid, since it looks for the alias `myaliasMy` instead of `myalias`.

This is alleviated by macros, and they allow such syntax to work.

* `macro mymacro ooc`
* `mymacroMy Message` This syntax is valid, unlike in the alias example.

Macros can be used to extremely shorten some commands, and replicate RoTRP style ability adding and removing.

* `macro ' ability add`
* `macro @ ability remove`
* `'Avul` Equivalent to `abiliy add Avul`
* `@Avul` Equivalent to `ability remove Avul`
* `macro # size`
* `#300` Equivalent to `size 300`
* `#200` Equivalent to `size 200`

However, there is a limit of 32 macros per player due to various reasons.

You can remove macros using the `unmacro` command.

* `unmacro #`