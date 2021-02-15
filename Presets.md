Presets are defined inside the `presets.json` file as a JSON list of objects.

Each preset must have a unique name, with a list of weighted materials:

    {
        "name": "mypreset",
        "items": [
            {
                "material": "STONE",
                "weight": 0.5
            },
            {
                "material": "COAL_ORE",
                "weight": 0.3
            },
            {
                "material": "IRON_ORE",
                "weight": 0.2
            }
        ]
    }

Each item is defined by:

* `material`: Bukkit/Spigot material's ID
* `weight`: distribution percentage in decimal form (ie, 0.5 for 50%)

To create "holes" inside the filled area, set one `material` to `null` or empty string:

    {
        "name": "mypreset",
        "items": [
            {
                "material": null,
                "weight": 0.2
            },
            {
                "material": "STONE",
                "weight": 0.6
            },
            {
                "material": "DIAMOND_ORE",
                "weight": 0.2
            }
        ]
    }
