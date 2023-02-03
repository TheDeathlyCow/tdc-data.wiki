# Bitwise and Arithmetic Binary Operators

This mod adds some handy bitwise and arithemtic operators to the `scoreboard players operation` command. 

# Syntax

```mcfunction
scoreboard players operation <targets> <target objective> <operator> <sources> <source objective>
```

New operators:

* `**=` Power/Exponent: Raises each `target`'s score to the power of `source`'s score, and stores the result in the `target`'s score.
* `log_b` Logarithm with arbitary base: Calculates the logarithm of each `target`'s score with base `source`. Rounds towards zero. For example, the expression _**x = log<sub>y</sub>(x)**_ in a scoreboard would be `scoreboard players operation x objectiveX log_b y objectiveY`.
* `&=` AND: Calculates the bitwise 'AND' of each `target`'s score and `source`'s score, and stores the result in the `target`'s score.
* `|=` OR: Calculates the bitwise 'OR' of each `target`'s score and `source`'s score, and stores the result in the `target`'s score.
* `^=` XOR: Calculates the bitwise 'XOR' of each `target`'s score and `source`'s score, and stores the result in the `target`'s score.
* `<<=` Signed left shift: Shifts each `target`'s score left by `source`'s score bits.
* `>>=` Signed right shift: Shifts each `target`'s score right by `source`'s score bits.
* `>>>=` Unsigned right shift: The same as `>>=`, except it treats the input as an unsigned integer. 

Note that if a score is not tracked for the given objective, then the score will default to 0.


# Unary Math Operations

Because the many mathematical operations have only one operand, they are handled as a separate subcommand of `/scoreboard players` called `tdcdata.function`. In cases where the output of a function is a float, the result will always be rounded towards zero. For example, `3.14` will become `3` and `-3.14` will become `-3`.

## Syntax 

```mcfunction
scoreboard players tdcdata.function <operator> <targets> <target objective>
```

Possible Operators:

* `~` Bitwise NOT: Performs the unary bitwise complement on each `target`'s score for the `target objective`. 
* `!` Logical NOT: Takes the logical (boolean) inverse of each `target`'s score for the `target objective`. Zero values are treated as `false`, and non-zero values are treated as `true`.
* `abs` Absolute value: Computes the absolute value of `target`'s score for the `target objective`.
* `sqrt` Square Root: Computes the square root of each `target`'s score for the `target objective`. Rounds towards zero. Negative inputs generate an error.
* `ln` Natural log: Computes the natural log (logarithm base *e*) of each `target`'s score for the `target objective`. Rounds towards zero. Negative inputs generate an error.
* `log2` Log base 2: Computes the log base 2 of each `target`'s score for the `target objective`. Rounds towards zero. Negative inputs generate an error.
* `log` Log base 10: Computes the log base 10 of each `target`'s score for the `target objective`. Rounds towards zero. Negative inputs generate an error.
* `rand` Random: For each `target` score, generates a random number and stores it into that score.

# Random

A new sub command of `/scoreboard players` that allows you to create random numbers with bounds more easily.

## Syntax

```mcfunction
scoreboard players tdcdata.random [<bound>]
```

## Arguments

* `bound`: Integer > 0. The maximum upper bound of the random number (exclusive). Must be positive. By default, there is no bound. 

## Usage

This command is best used with `execute store result`, as the command does not modify and scores or data storage, instead it returns the random number as the result for the command. 

Example usage:
```mcfunction
execute store result score Steve ExampleObjective run scoreboard players tdcdata.random 100
```