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

# Unary Math Operations

Because the many mathematical operations have only one operand, they are handled as a separate subcommand of `/scoreboard players` called `tdcdata.math`. The result of these operations always rounds down.

## Syntax 

```
scoreboard players tdcdata.math <operator> <targets> <target objective>
```

Possible Operators:

* `~` Bitwise NOT: Performs the unary bitwise complement on each `target`'s score for the `target objective`. 
* `!` Logical NOT: Takes the logical (boolean) inverse of each `target`'s score for the `target objective`. Zero values are treated as `false`, and non-zero values are treated as `true`.
* `sqrt` Square Root: Computes the square root of each `target`'s score for the `target objective`. Rounds down.
* `ln` Natural log: Computes the natural log (logarithm base `e`) of each `target`'s score for the `target objective`. Rounds down.
* `log2` Log base 2: Computes the log base 2 of each `target`'s score for the `target objective`. Rounds down.
* `log` Log base 10: Computes the log base 10 of each `target`'s score for the `target objective`. Rounds down.
* `sin` Sine: Computes the sine of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `cos` Cosine: Computes the cosine of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `tan` Tangent: Computes the tangentof each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `asin` Arc-sine: Computes the arc-sine or inverse sine of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `acos` Arc-cosine: Computes the arc-cosine or inverse cosine of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `atan` Arc-tangent: Computes the arc-tangent or inverse tangent of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `sinh` Hyperbolic Sine: Computes the hyperbolic sine of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `cosh` Hyperbolic Cosine: Computes the hyperbolic cosine of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
* `tanh` Hyperbolic Tangent: Computes the hyperbolic tangent of each `target`'s score for the `target objective`. Input is in degrees. Rounds down.
