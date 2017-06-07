## Introduction
Pretty straightforward as well, this state will be responsible for attacking and making combos. It will also shut down `attack_target` updating, making the player character completely locked on the current target. Either the attack must be stopped by the player, the targeted enemy die or be thrown out of the enemy detection area for the player character to be able to "see" the battlefield again and choose the next target.

The exception to this is countering, as the player's character "sixth-sense" or "battle-sense" will warn it about incoming attacks, and give it a chance to zone out of the attack state.

It should also handle damage to the enemy that is being hit.

## Ideas
- Tell if the attack is the first one, or part of a combo
- handle different attack "weights" like light, medium or heavy
- handle damage per animation, or per category of attack?
- modify damage according to player stats?

## Execution
It should listen to signals for taking damage, and have a variable indicating whether by the end of the attack animation the state should go back to ***Idle*** or re-enter ***Attack*** depending on if the attack button was pressed or not. It should also listen for counter input and keep updating the `counter_target` variable.

- **Variables**
  - `__parent`
  - `battle_brain`
  - `radar`
  - `target`
  - `counter_target`
  - `next_action` - initial value "Idle"
  - `damage` export ?
- **Custom Methods**
  - `hit_target(target)`
    - called at some point during attack animation
    - execute a `take_damage` method inside target, passing `damage` variable as a parameter
  - `take_damage(damage)`
    - if `battle_brain.get_vulnerability()`
      - `exit()`
      - transitions to ***TakeDamage*** state
  - `change_state(state)`
    - `exit()`
    - transitions to "state" (either ***Attack***, ***Counter*** or ***Idle***)
  - `choose_action()`
    - get's executed at the end of every attack animation
    - if `next_action` is "Idle"
      - `change_state("Idle")`
    - if `next_action` is "Attack"
      - `change_state("Attack")`
- **State's Standard Methods**
  - `enter(entity, target)`
    - set BattleBrain's focused to true
    - get enemies from `radar`
    - loop though enemies
      - if any of the enemies is equal to target
        - update internal `target` variable
    - signal animation to attack sending target
    - if there is not yet a connection:
      - connect a take_damage signal from the player to the `take_damage()` custom function.
  - `input(entity, event)`
    - if event is attack: 
      - change `next_action` variable to "Attack"
    - if event is counter AND conter_target is not `Null`:
      - `change_state("Counter")`
  - `update(entity, delta)`
    - `get_` counter targets from `battle_brain`
  - `exit()`
    - disconnect take_damage signal 
    - set BattleBrain's focused to false
    - resets internal `target` variable
    - reset `next_action` variable