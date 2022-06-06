# Execute if item
Adds a new condition to the `if` condition of the `execute command`. Allows the command to check if an item stored in block or entity is matches a given item predicate.

## Syntax

For entities:<br>
```execute if tdcdata.item entity <target> <slot> <item>```<br>
<br>
For blocks:<br>
```execute if tdcdata.item block <pos> <slot> <item>```<br>

## Arguments

`target`: Single entity. The target entity to test.
<br><br>
`pos`: Block position. The position of the block entity to test. 
<br><br>
`slot`: Item slot. The slot to check.
<br><br>
`item`: Item predicate. The item predicate to check against the item in the `slot`. May be given as a raw item or an item tag.
<br><br>
