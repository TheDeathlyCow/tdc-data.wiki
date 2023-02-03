The playanimation command can be used to force some entities to perform certain actions or animations, without causing many significant gameplay effects. The effects are hard-coded, and some are entity-specific.

# Syntax

```
tdcdata playanimation <target: Entity> <animation> <args...>
```

## Arguments

* `target`: Entity. The target of the animation.

## Animations

### Jump

Causes the target to jump

```
tdcdata playanimation <target: Entity> jump
```

### Hurt

Causes the target to play their hurt animation

```
tdcdata playanimation <target: Entity> hurt
```

### Jump

Causes the target to jump

```
tdcdata playanimation <target: Entity> jump
```

### Warn

Causes the target to warn. Note that this will only work if the target is a Polar Bear. Otherwise, it will generate an error.

```
tdcdata playanimation <target: Entity> warn <[state: Boolean=true]>
```

* `warn`: Boolean. Whether to start or stop warning.

# Output

The command returns a different value for each animation. 
The values returned are as follows:

* 0: Swing
* 1: Hurt
* 2: Jump
* 3: Warn

