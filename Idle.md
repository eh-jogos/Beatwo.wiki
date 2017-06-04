## Introduction
Not much to say here, it's the state it's in if there's no action going on.

## Execution
It will listen to input for attack or counter, and to signals in case of taking damage.

- **Variables**
  - `__parent`
  - `battle_brain`
  - `attack_target`
  - `counter_target`
- **Custom Methods**
  - `take_damage(damage)`
    - if `battle_brain.get_vulnerability()`
      - disconnect take_damage signal 
      - transitions to ***TakeDamage*** state
- **State's Standard Methods**
  - `enter(entity)`
    - `get_` both attack and counter targets from `battle_brain`
    - if there is not yet a connection:
      - connect a take_damage signal from the player to the take_damage custom function.
  - `input(entity, event)`
    - if event is attack:
      - transition to ***Attack*** state sending the target
    - if event is counter AND conter_target is not `Null`:
      - transition to ***Counter*** state sending the target
  - `update(entity, delta)` 
    - `get_` both attack and counter targets from `battle_brain`