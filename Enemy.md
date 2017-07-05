## Ideas
As with the player, I also want to keep general variables and signals on this node and trying to keep all the logic to the brains.

I think here this will be specially useful as there will be multiple enemies on the screen at the same time, and it might help managing each one, as well adding variety more easily?

Could I use this system to make different "classes" of enemies with lower effort?

What kind of parameters should the enemy have? Here goes some basic ideas:
- health
- strength ?
- damage of attacks ?
- speed ?
- weight?
- aggressiveness (or personality)?
- name?
- player ? Should the player character info be held here, or directly on the *EnemyBrain*? 

## Execution

- **Variables**
    - `health` export
- **Methods**
  - `set_health(hp)`
  - `internal_damage(dmg)`
    - will be executed by the player entity, when it hits an enemy
    - take dmg parameter and send down emiting the `internal_damage` signal
- **Godot's Cycle Functions**
  - `_ready()`


## Tree Structure