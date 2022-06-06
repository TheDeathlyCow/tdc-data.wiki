Adds an optional field called `tdcdata.type` to the `light` predicate within the `location` predicate. Can be specified as a string literal or as an object compound. `tdcdata.type` has two fields: a `type` string field, and an optional `include_sky_darkness` boolean field. If specified as a string literal, `type` is value of the string literal and `include_sky_darkness` will be true.

The `type` may be either `"block"` or `"sky"`. 

If the type is `"sky"`, `include_sky_darkness` will subtract the ambient darkness of the world from the sky light. By default `include_sky_darkness` is true.

# Examples

Some example use cases for this predicate.

Check that the current position has access to the sky:
```json
{
    "condition": "minecraft:location_check",
    "predicate": {
        "light": {
            "light": 15,
            "tdcdata.type": {
                "type": "sky",
                "include_sky_darkness": false
            }
        }
    }
}
```

Check that the location has any amount of block light:
```json
{
    "condition": "minecraft:location_check",
    "predicate": {
        "light": {
            "light": {
                "min": 1
            },
            "tdcdata.type": "block"
        }
    }
}
```