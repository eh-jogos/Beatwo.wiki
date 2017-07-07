## Introduction
The purpose of the ***Seek*** state will be to find a path from the enemy entity position to the player position. The path chosen should take into considerations other enemies positions to try and take a free spot close to the player. The enemy entity should also be vulnerable and take damage in case a thrown enemy hits it.

The ***Seek*** state should be active whenever the enemy entity hp is **greater than 0**, it is inside the **arena**, and the player character is **out of reach**. If the enemy entity HP reaches 0, it should be dead, if the player is not inside the arena, after the ***Spawn*** state, then it has been thrown out of the stage and should be considered dead. If the player is inside the attack reach of the enemy entity, then it should transition to the ***Battle*** state.

## Execution
The state should listen to signals in order to transition to ***TakeDamage*** or ***Battle*** states, accordingly. It should also update the enemy entity's position.

- **Variables**
  - `target_range` - get player's `radar`?
  - `target_pos` - get `player_pos` node from *EnemyBrain*
- **Custom Methods**
  - `take_damage(dmg)` - called by "Enemy" entity, when it receives damage, instead of using a "internal signal"
    - `exit()` 
    - transitions to ***TakeDamage***
  - `go_battle()`
    - `exit()`
    - transitions to ***Battle***
- **State's Standard Methods**
  - `enter(entity)`
    - connect `radar`'s "EnterBody" signal to `go_battle()` ?? **OR SHOULD I REFACTOR ALL THE STATE TRANSITIONS TO USE A STANDARD FUNCTION** ??? 
  - `update(entity,delta)`
    - Use dotproduct to find a path to the player?
    - check if that path is clear? use raycastings?
    - if it's not, walk up or down?
    - or just walk on the path without checking if it's clear, and just deal with collisions when they happen?
  - `exit()` ?
    - disconnect `radar`'s "EnterBody"