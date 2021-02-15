RandomFill command's syntax is similar to the `fill` command's one:

    /randomfill <from> <to> <preset>

Or using its alias:

    /rfill <from> <to> <preset>

Example:

    /randomfill ~ ~-1 ~4 ~3 ~-20 ~7 minepit

## Arguments

* `<from>`: area coordinates of the first corner
* `<to>`: area coordinates of the opposite corner
* `<preset>`: name of the preset (as defined in the "presets.json" file)

Coordinates can be specified as absolute (`123 64 354`) or relative with the "~" notation (`~ ~-1 ~4`); right now there is no support for the "^" notation.

## Permissions

Use the `ingannatore.randomFill` permission; by default only OPs can use this command.

## Command blocks

This command can also be used in a command block; in such case, relative coordinates will be calculated from the command block's position.

Public command block can be used by players even if they are not an OP.
