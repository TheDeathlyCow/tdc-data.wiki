The playanimation command can be used to force some entities to perform certain actions or animations, without causing many significant gameplay effects. The effects are hard-coded, and some are entity-specific.

# Syntax

```mcfunction
tdcdata playanimation <target> <animation> <args>
```

## Arguments

* `target`: Entity. The target of the animation.

## Animations

### Swing

Causes the target to swing the specified hand

```mcfunction
tdcdata playanimation <target> swing <hand>
```

* `hand`: Either `mainhand` or `offhand`. The hand to be swung.

Returns `0` if the main hand was swung, and `1` if the off-hand was swung.

### Hurt

Causes the target to play their hurt animation

```mcfunction
tdcdata playanimation <target> hurt
```

Returns `0` if the target could play a hurt sound, else returns `1`.

### Jump

Causes the target to jump

```mcfunction
tdcdata playanimation <target> jump
```

Returns `0`.

### Warn

Causes the target to warn. Note that this will only work if the target is a Polar Bear. Otherwise, it will generate an error.

```mcfunction
tdcdata playanimation <target> warn [<state>]
```

* `state`: Boolean. Whether to start or stop warning.

Returns `0` if the `state` was `false`, and `1` if the `state` was `true`.
