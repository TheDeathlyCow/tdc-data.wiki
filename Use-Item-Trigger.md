The Use Item trigger is invoked whenever the player attempts to use any item, except air. 

# JSON Format

The `trigger` field of the advancement criterion should be set to `tdcdata:use_item`.

It has three optional conditions:

* `player`: A standard player predicate, common to all triggers. The player that used the item.
* `item`: An item predicate, in the same format as is commonly used in vanilla. The item that was used.
* `hand`: A hand predicate. The hand that used the item. 

## Hand Predicate

The Hand Predicate is a custom predicate unique to this advancement trigger. It can either be a string or a compound. If it is a compound, the only field is a string called `hand`. The value of the string can be either `main_hand` or `off_hand`, case insensitive. 

### Example

```json
{
    "trigger": "tdcdata:use_item",
    "conditions": {
        "player": {
            "equipment": {
                "head": {
                    "items": [
                        "minecraft:iron_helmet"
                    ]
                }
            }
        },
        "item": {
            "items": [
                "minecraft:clock"
            ]
        },
        "hand": "main_hand"
    }
}
```