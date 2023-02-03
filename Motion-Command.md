The motion command can be used to apply motion to entities. Motion can be used to push entities in certain directions.

# Syntax

```
tdcdata motion <target: Entity> <velocity: Position>
```

## Arguments

* `target`: Entity. The target to apply the motion to.
* `velocity`: Position. The velocity to apply to the entity. Note that only relative coordinate syntax is allowed here, using absolute numbers will result in an error.

## Output

If successful, returns the magnitude of the `velocity` vector cast to an int. 

Note that using any absolute coordinates (i.e., coordinates that don't start with `~` or `^`) will result in an error! 

## Examples

Push self up
```
tdcdata motion @s ~ ~0.1 ~
```

Push self up and forward

```
tdcdata motion @s ^ ^0.1 ^0.1
```

