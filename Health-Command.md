

The health command allows commands to get and modify the health of a living entity (including players) without having to use `/data`. The command works similarly to `/scoreboard players`.  


# Syntax

## Get

Current and max
```
tdcdata health get <target> [(current | max)]
```
### Arguments
* `target`: Single entity. The target to get the health of.
* `current`: Returns the `target`'s current health. This is an optional argument, as this is the default behaviour of `get`. 
* `max`: Returns the maximum health that the `target` can have.

### Output

Returns the result of the get operation to the command output. If the `target` is not a living entity, throws an exception instead.

## Add, remove, set

Each of these sub-commands are fairly similar, performing an operation on their target's health. 

### Syntax

```
tdcdata health (add | remove | set) <targets: Entities> <amount> [<clamp: true>]
```

### Arguments

* `targets`: Collection of entities. The targets to modify the health of.
* `amount`: Integer >= 0. The amount of health to add/remove/set on the targets.
* `clamp`: Boolean, default = true. If true, clamps the result of the operation between 0 and each target's maximum health. 
* `add`: Adds `amount` of health to each target's current health. 
* `remove`: Removes `amount` of health from each target's current health. 
* `set`: Set the health of each target to `amount`. 


### Output

Returns the sum of the health of targets after execution to the command result. If a target is not a living entity (doesn't have health, ie boats) and only a single target was selected, then throws an exception. If multiple targets were selected, then non-living targets are silently skipped. 
