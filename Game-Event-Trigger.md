The Player Trigger Game Event trigger is invoked whenever a player emits *any* game event - regardless of whether or not anyone heard it. This is different from the Sculk Sensor/Shrieker and Alert Warden trigger in that a specific listener in the world does not need to hear the event - the player just needs to emit it.

# JSON Format

The `trigger` field of the advancement criterion should be set to `tdcdata:player_trigger_game_event`.

It has two optional conditions:

* `player`: A standard player predicate, common to all triggers. The player that triggered the event.
* `event`: A [Game Event Predicate](https://github.com/TheDeathlyCow/tdc-data/wiki/Game-Event-Predicate). The event that the player triggered.

# Example

Entry in example datapack: https://github.com/TheDeathlyCow/tdc-data/blob/master/docs/example/ExampleDatapack/data/example/advancements/vibrations_example/dont_sneak.json

