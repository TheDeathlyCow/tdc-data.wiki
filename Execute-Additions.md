# Execute Store Attribute

Stores the result or success of a command into an entity attribute 

## Syntax
```mcfunction
execture store (result|success) tdcdata.attribute <target> <attribute> base <scale>
```

```mcfunction
execture store (result|success) tdcdata.attribute <target> <attribute> modifier <uuid> <name> <scale> (add|multiply|multiply_base)
```

## Arguments

* `target`: Single entity. The target with an attribute to store the result/success in
* `attribute`: Attribute. The namespaced ID of the attribute of `target` to store the result/success in
* `scale`: Float. The scale by which to multiply the result/success before storing it in the `target`'s `attribute`. 
* `uuid`: UUID. The ID of the attribute modifier.
* `name`: String. The name of the attribute modifier

# Execute if InPose

Adds a new condition to the `if` parameter of `/execute`. Allows the command to check if an entity is in a particular pose. Goes well with [/playanimation](https://github.com/TheDeathlyCow/tdc-data/wiki/Play-Animation-Command).

## Syntax

```mcfunction
execute (if|unless) tdcdata.inpose <target> <pose>
```

The `pose` is an enum, and refers to the pose to check that the entity is currently in, such as `standing`, `sleeping`, or `crouching`.

# Execute if item
Adds a new condition to the `if` parameter of `/execute`. Allows the command to check if an item stored in a block or entity matches a given item predicate.

## Syntax

For entities:
```mcfunction
execute (if|unless) tdcdata.item entity <target> <slot> <item>
```

For blocks:
```mcfunction
execute (if|unless) tdcdata.item block <pos> <slot> <item>
```

## Arguments

* `target`: Single entity. The target entity to test.
* `pos`: Block position. The position of the block entity to test. 
* `slot`: Item slot. The slot to check.
* `item`: Item predicate. The item predicate to check against the item in the `slot`. May be given as a raw item or an item tag.
