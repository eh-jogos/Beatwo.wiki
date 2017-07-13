## Introduction
State to deal with receiving damage for the enemy. Will the enemy have "invulnerability" frames as well as the player?

## Execution
It will receive the amount of damage taken from the enemy attack, process that damage, and play the "taking a hit" animation. If the player takes another hit before this animation is over, it should re-enter this state. If it doesn't if should go back to ***Batle*** immediately, maybe with some "aggressiveness boost"? If the enemy has fallen down or has been thrown it will need to go through a `recover()`animation, but I think it should still be vulnerable during this phase.

- **Variables**
  - `__parent`
- **Custom Methods**
  - `recover()`
    - get's called once animation ends?
    - play's recovery animation?
  - `back_to_battle()`
    - get's called at the end of take damage animation in case the enemy hasn't been thrown out, or at the end of recovery animation, in case the enemy has been thrown out.
  - `combo_damage()`
    - re-enters ***TakeDamage***
- **State's Standard Methods**
  - `enter(entity, damage)`
    - signal damage animation
    - subtract damage from the current health and `set_` the new value
    - if there is no connection yet:
      - connect a take_damage signal from the player to the `combo_damage()` custom function
  - `exit()`
    - disconnect `take_damage` signal