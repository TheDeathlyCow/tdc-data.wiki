A game event predicate is a new type of predicate used by advancement criteria (aka triggers). Game events are the events are mostly used to trigger things like sculk sensors, but they are also used in a couple of other places. Therefore, not all game events are necessarily sculk events. However, in vanilla most, if not all, game events that players can trigger in vanilla are also sculk sensor events. Mods may add events that can be triggered by players but are not listened to by sculk sensors, however, and those can also be used here. 

# JSON Structure

* `events`: A list of game event resource locations. Example: `minecraft:step`. 
* `tag`: A [game event tag](https://minecraft.fandom.com/wiki/Tag#Game_events) resource location. Example: `minecraft:vibrations`. 
* `frequency`: An integer range representing the frequency of an event in a sculk sensor. Only applies if the event is listened to by sculk sensors. Frequency values and game events are listed on the [Minecraft Wiki](https://minecraft.fandom.com/wiki/Sculk_Sensor?so=search#Vibration_amplitudes)

Example predicates:
```json
{
    "events": [
        "minecraft:step"
    ],
    "tag": "minecraft:vibrations",
    "frequency": 1
}
```

```json
{
    "tag": "minecraft:warden_can_listen",
    "frequency": {
        "min": 1,
        "max": 3
    }
}
```

# Examples

The Game Event predicate is used by the various game event and sculk vibration advancement triggers. Examples can be found in the example datapack:
https://github.com/TheDeathlyCow/tdc-data/tree/master/docs/example/ExampleDatapack/data/example/advancements/vibrations_example
