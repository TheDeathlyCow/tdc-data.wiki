A game event predicate is a new type of predicate used by advancement criteria (aka triggers). Game events are the events are mostly used to trigger things like sculk sensors, but they are also used in a couple of other places. Therefore, not all game events are necessarily sculk events. However, in vanilla most, if not all, game events that players can trigger are also sculk sensor events. 

# JSON Structure

* `events`: A list of game event resource locations. Example: `minecraft:step`. 
* `tag`: A [game event tag](https://minecraft.fandom.com/wiki/Tag#Game_events) resource location. Example: `minecraft:vibrations`. 
* `frequency`: An integer from 1 to 15 representing the frequency of an event in a sculk sensor. Only applies if the event is listened to by sculk sensors. 

Example predicate:
```json
{
    "events": [
        "minecraft:step"
    ],
    "tag": "minecraft:vibrations",
    "frequency": 1
}
```