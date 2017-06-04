## Introduction
This is the second highest action from the ActionMachine. It can interrupt every action besides countering and recover. It must process the damage taken.

## Execution
It will receive the amount of damage taken from the enemy attack, process that damage, and play the "taking a hit" animation. If the player takes another hit before this animation is over, it should re-enter this state. If it gets to the end of it without taking another hit, it should trigger invulnerability, play the recover animation and go to ***Idle***.

As it's able to counter, it must keep track of the `counter_target`

- **Variables**
  - `__parent`
  - `battle_brain`
  - `counter_target`
- **Custom Methods**
  - `recover()`
    - get's called every time the take_damage animation ends
    - `exit()`
    - `battle_brain.set_vulnerability(false)`
    - play recovery animation
    - play invulnerability animation
  - `back_to_idle()`
    - get's called once "recovery" animation ends
    - go to ***Idle***
  - `combo_damage()`
    - re-enter ***TakeDamage*** state
- **State's Standard Methods**
  - `enter(entity, damage)`
    - signal damage animation
    - subtract damage from the current health and `set_` the new value.
    - if there is not yet a connection:
      - connect a take_damage signal from the player to the `combo_damage()` custom function.
  - `input(entity, event)`
    - if event is counter and counter_target is not NULL:
      - `exit()`
      - go to ***Counter*** state
  - `update(entity, delta)` 
    - `get_` counter targets from `battle_brain`
  - `exit()`
    - disconnect take_damage signal
