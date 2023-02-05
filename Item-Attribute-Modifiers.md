Item Attribute Modifiers are a datapack category that can be used to specify attribute modifiers for the 'generic' version of *any* item. 'Generic' meaning the default version you get from the Creative Inventory/JEI, crafting or `/give` without specifying any NBT data. They can be used to add (or change) attribute modifiers of *any* attribute for *any* item, making them particularly useful for mod pack compatibility. 

# JSON Format

Item Attribute Modifiers are specified by datapacks in the directory `data/[namespace]/tdcdata/item_attribute_modifiers/`.

This goes without saying, but it is strongly recommended you understand how attributes and attribute modifiers work before attempting to add these modifiers. Especially how the UUID works. The Minecraft Wiki is a useful starting point if you don't understand them already: https://minecraft.fandom.com/wiki/Attribute

They have the following format:

* `item`: Resource Location. The Resource Location of any item to apply the attribute modifiers to.
* `slot`: Enum: one of `mainhand`, `offhand`, `feet`, `legs`, `chest`, `head` (case sensitive). The equipment slot that the attribute modifier applies to. This may work with mods that extend the `EquipmentSlot` enum via Fabric ASM, however this is untested. 
* `attribute_modifiers`: List of [attribute holders](#Attribute-Holders). May also be a single object. These attribute holders will be applied to the `item` when equipped in the given `slot`. 

### Attribute Holders

Attribute holders have the following JSON-format:
* `attribute`: Resource Location. The location/id of the attribute to apply the modifier to. For example: `minecraft:generic.armor` or `frostiful:generic.frost_resistance` (a modded attribute). 
* `modifier`: A compound of the following format:
    * `uuid`: UUID string. The UUID of the attribute modifier.
    * `operation`: Enum, one of `ADDITION`, `MULTIPLY_BASE`, or `MULTIPLY_TOTAL` (case insensitive). The operation mode of the attribute modifier. See the Minecraft wiki for details on how this works. 
    * `value`: Double. The value of the attribute modifier `operation`.
    * `name` (Optional): String. The name of the attribute modifier. Defaults to the empty string.

# Examples

An example item attribute modifier can be found in the Example Datapack Here: https://github.com/TheDeathlyCow/tdc-data/blob/master/docs/example/ExampleDatapack/data/example/tdcdata/item_attribute_modifiers/speedy_boots.json

Another one of my mods, Frostiful, implemented an identical system that was ported to this mod you can find the item attribute modifiers used in that mod [here](https://github.com/TheDeathlyCow/frostiful/tree/main/src/main/resources/data/frostiful/frostiful/item_attribute_modifiers). Just note that the item attribute modifiers in that mod are under `data/[namespace]/frostiful/item_attribute_modifiers`, and NOT `data/[namespace]/tdcdata/item_attribute_modifiers` (as in this mod).
