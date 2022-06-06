# Bitwise and Arithmetic Binary Operators

This mod adds some handy bitwise and arithemtic operators to the `scoreboard players operation` command. 

# Syntax

```
scoreboard players operation <targets> <target objective> <operator> <sources> <source objective>
```

New operators:

* `**=` Power/Exponent: Raises each `target`'s score to the power of `source`'s score, and stores the result in the `target`'s score.
* `&=` AND: Calculates the bitwise 'AND' of each `target`'s score and `source`'s score, and stores the result in the `target`'s score.
* `|=` OR: Calculates the bitwise 'OR' of each `target`'s score and `source`'s score, and stores the result in the `target`'s score.
* `^=` XOR: Calculates the bitwise 'XOR' of each `target`'s score and `source`'s score, and stores the result in the `target`'s score.
* `<<=` Signed left shift: Shifts each `target`'s score left by `source`'s score bits.
* `>>=` Signed right shift: Shifts each `target`'s score right by `source`'s score bits.
* `>>>=` Unsigned right shift: The same as `>>=`, except it does not shift the sign bit.
* `log=` Logarithm: Calculates the logarithm of each `target`'s score with base `source`. Rounds down.

Note that if a score is not tracked for the given objective, then the score will default to 0.

# NOT operation

Because the NOT operation has only one operand, it is handled as a separate subcommand of `/scoreboard players`.

# Syntax 

```
scoreboard players tdcdata.not <targets> <target objective>
```

Performs the unary bitwise complement on each `target`'s score for the `target objective`. 

