

The health command allows commands to get and modify the health of a living entity (including players) without having to use `/data`. The command works similarly to `/scoreboard players`.  

# Command structure 
A quick visual guide to the structure of the command.

![](https://github.com/TheDeathlyCow/tdc-data/blob/master/docs/command_charts/health.png)

# Subcommands

## Get

### Syntax

Current and max
```
health get <target> [(current | max)]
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
health (add | remove | set) <target> <amount> [<clamp: true>]
```

### Arguments

* `target`: Single entity. The target to modify the health of.
* `amount`: Integer >= 0. The amount of health to add/remove/set on the target.
* `clamp`: Boolean, default = true. If true, clamps the result of the operation between 0 and the target's maximum health. 
* `add`: Adds `amount` of health to the target's current health. 
* `remove`: Removes `amount` of health from the target's current health. 
* `set`: Set the health of the target to `amount`. 


### Output

Returns the health of the target after execution to the command result. If the `target` is not a living entity, throws an exception instead.

