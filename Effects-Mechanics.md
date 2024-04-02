# Effects Mechanics

For the moment, there is two effects mechanics :

## Simple Effect Mechanic

This mechanic give to the ennemy a configurable effect.

### Fields

- effect : the effect you want to give to the player
- duration : the effect duration (In ticks)
- amplifier : the effect amplifier

### Exemple
```yml
  Mechanics:
    effect:
      effect: poison
      duration: 2000
      amplifier: 1
```