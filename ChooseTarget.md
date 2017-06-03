## Introduction
The ***ChooseTarget*** state is responsible for monitoring all enemies inside the Detection Area, sorting and locking them under `attack_target`or `counter_target`.

## Execution
It will monitor the enemies proximity to the player and choose the closest one as the `attack_target`. 

It will also monitor their behavior and trigger a "incoming attack alert" whenever an enemy starts an attack towards the player. If more than one enemy start attacking at the same time, it will respond with a list of targets that are triggering the "incoming attack alert". 

Once there's no more enemies inside the Detection Area it will transition back to the ***DetectEnemy*** state.

- **Variables**
  - `__parent`
  - `battle_brain` 
  - `radar`
  - `temp_attack_target`
  - `temp_counter_target` (maybe as a list??)
- **Custom Methods**
  - `back_to_detect_enemies()`
    - resets `temp_` variables
    - use battle_brain's `set_` functions to update target vars
    - disconnect counter alert signal
    - transition to ***DetectEnemy***
  - `incoming_attack(Node)`
    - push received node to `temp_counter_target` list
    - `battle_brain.set_counter_target(Node)` as `temp_counter_target`
  - `warning_timed_out()`
    - resets `temp_counter_target`
    - `battle_brain.set_counter_target(Node)` as `temp_counter_target`
- **State's Standard Methods**
  - `enter(entity)`
    - updates radar to get the enemy detection area from the entity
    - If it is not yet connected:
      - connect to signals of counter alert end
  - `event(entity, delta)`
    - gets all enemies that are inside radar area
    - if there are no enemies in the area
      - `back_to_detect_enemies()`
    - else
      - create a variable for `smallest_distance` and assign it a impossibly large value.
      - loop through the enemies
        - finds the distance from the enemy to the player. [This might help](http://docs.godotengine.org/en/stable/learning/features/math/vector_math.html)
        - compare this distance to `smallest_distance` and if it's smaller:
          - update `smallest_distance`
          - update `temp_attack_target`
        - If it is not yet connected:
          - connect a signal to this enemy, so that it triggers if it attacks, and sends an argument identifying who it's coming from.
      - `BattleBrain.set_attack_target(Node)` as `temp_attack_target`
      - `BattleBrain.set_counter_target(Node)` as `temp_counter_target`
