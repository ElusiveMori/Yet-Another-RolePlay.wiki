YARP takes a few liberties with it's command, changing up the syntax in many places.
This page is meant to point out the differences between RoTRP and YARP.

This list is not comprehensive, do drop me a message if I forgot something.

### The ' prefix
The ' symbol has been removed from most commands, with the exception of it's usage in adding abilities.  
For example:  
`'fa` -> `fa`  
`'nc` -> `nc`  
`'pause` -> `pause`  
And so on.

### Tint
`tint` now has the following usage: `tint 50 75 100 0` - with values from 0 to 100, spaces between arguments.

### Adding abilities
Abilities are not yet properly supported. You can use `'superblink` or `'waygate`, everything else you need to add using ability [[codes|Ability Listing]].

Some useful codes are:  
`Avul` for invulnerability
`Sshm` and `Ashm` for shadowmeld  
`ACes` for 100% evasion  

### SFX/AFX

This is yet unimplemented. Sorry.

### Animation looping

You can queue up an amount of certain animations using `play <anim> <times>`, for example `play attack 100` will play the attack anim 100 times.

### Weather

Weather is now controlled using [[regions|Command-Listing#region-commands]].