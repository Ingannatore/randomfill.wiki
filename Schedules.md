Schedules are defined inside the `schedules.json` file as a JSON list of objects.

Each schedule is defined by the following properties:

* `name`: unique name for the schedule
* `world`: name of the world where the schedule must run
* `from`: absolute coordinates of the first corner
* `to`: absolute coordinates of the second corner
* `preset`: name of the [preset](Presets.md) to use
* `when`: Minecraft [daytime](https://minecraft.gamepedia.com/Daylight_cycle) (in ticks, from 0 to 24000) when the schedule must run
* `enabled`: `true` if the schedule is active, `false` otherwise

Example:

    {
        "name": "testschedule",
        "world": "world",
        "from": {
            "x": 64,
            "y": 73,
            "z": 176
        },
        "to": {
            "x": 63,
            "y": 74,
            "z": 177
        },
        "preset": "example",
        "when": 18000,
        "enabled": false
    }

## Relative coordinates

Relative coordinates **can not** be used in a schedule because its execution is delegated to a server-side process, therefore there is no actor (block, player or entity) to associate it with.
