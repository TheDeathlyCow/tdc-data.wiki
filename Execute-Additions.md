# Execute if item
Adds a new condition to the `if` parameter of `/execute`. Allows the command to check if an item stored in a block or entity matches a given item predicate.

## Syntax

For entities:
```
execute (if | unless) tdcdata.item entity <target> <slot> <item>
```

For blocks:
```
execute (if | unless) tdcdata.item block <pos> <slot> <item>
```

## Arguments

* `target`: Single entity. The target entity to test.
* `pos`: Block position. The position of the block entity to test. 
* `slot`: Item slot. The slot to check.
* `item`: Item predicate. The item predicate to check against the item in the `slot`. May be given as a raw item or an item tag.
