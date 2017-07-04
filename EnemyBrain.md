## Introduction.
The *EnemyBrain* will be the first time I'll ever try to code an AI. I've read some tutorials about it, some articles, but never tried it before.

I'm planning have a State Machine for the AI's behavior, and one for animation. I think it's useful to separate them as there should be more behaviors than animations, but if they turn out having similar states, and similar relationships between the states, I'll think about merging them.

## Enemy Behavior
- while spawning, it should have no behavior, except for it's animation.
- once on the arena, it should ***seek*** the player
  - while seeking, should it aim for the player itself, or for a free position around the player?
- once inside the player's range, it should switch to ***battle*** mode
  - should I take the enemydetection range out of the player?
  - should I create one inside the enemy, which only listen's to the player?
  - should I use raycasting? Do i even need to?
  - attacking should be a method of the battle state or another state itself? 
- how should I deal with collisions?
  - Is it important to check collisions among enemies while they are walking?
  - while they are being thrown? 
- ***TakeDamage***

## Enemy Animation
- Spawn
- Chase
- Idle
- Attack
- TakeDamage
- ThrownOut
- Recover (Get up??)

## Execution
As with the *BattleBrain* on the player, the *EnemyBrain*'s main purpose will be to store variables related to Battle status and that are relevant for the AI's decision making.

The *EnemyBrain* must know the player's position to be able to track it, so that is probably the most important information it must have.

- **Variables**
  - `__player`
  - `__player_pos`
- **Methods**
  - `get_player()`
  - `get_player_pos()`
- **Godot's Cycle Methods**

## Child FSMs
- **ActionMachine**
  - Disabled
  - Seek
  - Battle
  - TakeDamage
- **AnimationMachine**
  - Spawn
  - Chase
  - Idle
  - Attack
  - TakeDamage
  - ThrownOut
  - Recover (Get up??)