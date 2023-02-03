The freeze command allows commands to get and modify the freezing ticks of entities (including players) without having to use `/data`. The command works similarly to `/scoreboard players`.  

# Command structure 
A quick visual guide to the structure of the command.

![](https://github.com/TheDeathlyCow/tdc-data/blob/master/docs/command_charts/freeze.png)

# Subcommands

## Get

### Syntax

Current and max
```mcfunction
tdcdata freeze get <target> [(current|max)]
```
Progress:
```mcfunction
tdcdata freeze get <target> progress [<scale>]
```

### Arguments
* `target`: Single entity. The target to get the freezing ticks of.
* `current`: Returns the `target`'s current amount of freezing ticks. This is an optional argument, as this is the default behaviour of `get`. 
* `max`: Returns the maximum number of freezing ticks that the `target` can have. In vanilla, this is always 140.
* `progress`: Returns the percentage progress of frozen ticks this entity currently has, multiplied by `scale`.
* `scale`: Float, default = 100.0. The amount to scale the result of `progress` by. Will not exceed 100%.

### Output

Returns the result of the get operation to the command output.

## Add, remove, set

Each of these sub-commands are fairly similar, performing an operation on each of their target's freezing ticks. 

### Syntax

```mcfunction
tdcdata freeze (add|remove|set) <targets> <amount> [<clamp>]
```

### Arguments

* `targets`: Multiple entities. The targets to get the freezing ticks of.
* `amount`: Integer >= 0. The amount of freezing ticks to add/remove/set on each target.
* `clamp`: Boolean, default = true. If true, clamps the result of the operation between 0 and each target's maximum frozen ticks (typically 140). 
* `add`: Adds `amount` of freezing ticks to each target's current freezing ticks. 
* `remove`: Removes `amount` of freezing ticks from each target's current freezing ticks. 
* `set`: Set the freezing ticks of each target to `amount`. 


### Output

Returns the sum of the freezing ticks of each target after execution to the command output.


