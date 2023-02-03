# Execute Store Attribute

Stores the result or success of a command into an entity attribute 

## Syntax
```
execture store (result | success) tdcdata.attribute <target: Entity> <attribute> base <scale: Float>
```

```
execture store (result | success) tdcdata.attribute <target: Entity> <attribute> multiplier <uuid: UUID> <name: String> <scale: Float> (add | multiply | multiply_base)
```

## Arguments

* `target`: Single entity. The target with an attribute to store the result/success in
* `attribute`: Attribute. The namespaced ID of the attribute of `target` to store the result/success in
* `scale`: Float. The scale by which to multiply the result/success before storing it in the `target`'s `attribute`. 
* `uuid`: UUID. The ID of the attribute modifier.
* `name`: String. The name of the attribute modifier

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
