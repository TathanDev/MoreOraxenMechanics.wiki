# Effects Mechanics

For the moment, there is two effects mechanics :

## Simple Effect Mechanic

This mechanic give to the ennemy a configurable effect.

### Fields

- effect : the effect you want to give to the player
- duration : the effect duration (In ticks)
- amplifier : the effect amplifier

### Example
```yml
  Mechanics:
    effect:
      effect: poison
      duration: 2000
      amplifier: 1
```

## Ranged Effect Mechanic

This mechanic give to all ennemies a configurable effect in a configurable range.

### Fields

- effect : the effect you want to give to the player
- duration : the effect duration (In ticks)
- amplifier : the effect amplifier
- size : the range of the box around the player where all the entity will have the effect. (In Blocks)

### Example
```yml
  Mechanics:
    effect_range:
      effect: glowing
      duration: 2000
      amplifier: 1 
      size: 6.0
```