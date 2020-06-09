With the MOP 2.7, a set of console commands has been introduced. All commands look like this:

`mop <command>`

Some commands may also have extra arguments, so for instance:

`mop <command> <argument_0> <argument_1> <argument_2>...`

Here you can find the list of all available commands:

## mop help

Returns the list of all available commands.

## mop version

Returns the current version of MOP.

## mop rules

Show the list of active rules and loaded rule files

## mop wiki

Opens the wiki page of rule files.

## mop reload

Forces MOP to reload rule files.

## mop new < file name (optional) >

If no argument is provided, creates Custom.txt rule file.

if argument is provided, creates a new rule file like it's a mod rule file (so for instance "Blah_blah.mopconfig")

**WARNING:** Disable removing of unused rule files first!

Creates a new custom rule file.

## mop open < file name >

Opens the rule file by name

## mop delete < file name >

Deletes the rule files loader.

Use `mop reload` after using it, in order to apply the changes!

## mop sector_debug (true/false)

_Added in MOP 2.8.3._

Enabled renderers of sectors.

## mop cat < file name >

Print the content of a rule file.

## mop c████y

mooo