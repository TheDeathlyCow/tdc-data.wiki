The Player Trigger Sculk Sensor trigger is invoked whenever the player alerts any Sculk Sensor.


This advancement trigger is basically the same as the [Sculk Shrieker trigger](https://github.com/TheDeathlyCow/tdc-data/wiki/Sculk-Shrieker-Trigger), except this is only for Sculk Sensor.


# JSON Format

The `trigger` field of the advancement criterion should be set to `tdcdata:player_trigger_sculk_sensor`.

It has three optional conditions:

* `player`: A standard player predicate, common to all triggers. The player that triggered the event.
* `event`: A [Game Event Predicate](https://github.com/TheDeathlyCow/tdc-data/wiki/Game-Event-Predicate), in the same format as is commonly used in vanilla. The game event that the player triggered. 
* `listener`: A standard location predicate, of the same format commonly used in vanilla advancements. The Location of the Sculk Sensor. 

### Example

Entry in example datapack: https://github.com/TheDeathlyCow/tdc-data/blob/master/docs/example/ExampleDatapack/data/example/advancements/vibrations_example/vibrate_sculk_sensor.json
