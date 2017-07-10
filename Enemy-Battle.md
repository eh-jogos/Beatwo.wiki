## Introduction
While on ***Battle*** state, the enemy and the player are within each other's reach, so the AI needs a strategy. The objective of the AI is to present an interesting challenge to the player.

The enemy will have the following actions at it's disposal:
- idle
- attack
- move?
- grab?
- counter?

Maybe I should take a look at other beat'em up to see what are the usual actions of the enemies?

How will each enemy articulate it's attacks with other enemies?

What will be the enemy's battle strategy? How will they decide between the actions, or even know which actions they're in? Should I use a hierarchical FSM?

Though I feel like I'm getting ahead of myself. For now I guess the enemies could just have a simple timer. While the timer is counting down, the enemy could stay on idle, and when it reaches 0 the enemy attacks. Once the attack animation is over it restarts the timer.

Then you can start to improve upon this logic at baby steps. Maybe use "personality" or "aggressiveness" to make attacks more or less frequent, or make enemies try to combo, or exploit player vulnerability by ganging up.

## Execution
For now, enemies will have one timer, that will dictate whether to attack or to idle. If timer is above 0, keep idling. When timer reaches 0 executes attack. It will also connect with some signals to be able to deal damage to the player, in case it's attack hits, to transition to take damage, in case the enemy is interrupted, or to restart the timer

- **Variables**
  - `target`
  - `target_pos`
  - timer
- **Custom Methods**
  - `take_damage(dmg)` - activated on internal signal
    - transitions to ***TakeDamage***
  - `idle_timer()` - starts timer
  - `deal_damage(dmg)` - activated by signal, deals damage to target
  - `attack(target)`
  - `idle()`
- **State's Standard Methods**
  - `enter(entity)`
    - initialize `target` and `target_pos`
    - connect `take_damage`
    - start timer
    - `idle()`
  - `update(entity, delta)`
    - check timer
      - calls `attack(target)`if timer is 0
