The Player Alerts Warden trigger is invoked whenever the player alerts any Warden. 'Alerting' a warden will only happen if they don't already have interest the player. 

This advancement trigger very similar to the [Sculk Sensor](https://github.com/TheDeathlyCow/tdc-data/wiki/Sculk-Sensor-Trigger) and [Sculk Sensor](https://github.com/TheDeathlyCow/tdc-data/wiki/Sculk-Shrieker-Trigger), except that the listener is an entity.

# JSON Format

The `trigger` field of the advancement criterion should be set to `tdcdata:player_alerts_warden`.

It has three optional conditions:

* `player`: A standard player predicate, common to all triggers. The player that triggered the event.
* `event`: A [Game Event Predicate](https://github.com/TheDeathlyCow/tdc-data/wiki/Game-Event-Predicate), in the same format as is commonly used in vanilla. The game event that the player triggered. 
* `listener`: A standard entity predicate, of the same format commonly used in vanilla advancements. The Warden entity that was alerted.

### Example

Entry in example datapack: https://github.com/TheDeathlyCow/tdc-data/blob/master/docs/example/ExampleDatapack/data/example/advancements/vibrations_example/alert_a_warden.json
