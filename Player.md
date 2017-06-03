## Ideas
I'm experimenting with keeping some general variables in the player and creating methods to be able to get or set them. But I'm avoiding putting any logic in here. 

The goal is that any Actor that has the same parameters and methods of the player, could receive a BattleBrain and work off the bat?

I don't know how useful this is as I don't plan on having a second player. If it makes things easier for the BattleBrain and code organization that's good enough, maybe.

I think some signals should also be centralized on the player, either as the receiving end of external signals as well as the emitter from internal signals, so that any connection is easier to track.

Once the basic mechanics are working I should also really think about what parameters I can put in the player that are useful to export so I can quickly change the gameplay experience for testing and balancing purposes. Here goes some ideas:
- health
- strength ?
- speed ?
- damage of light attacks
- damage of meidum attacks ??
- damage of heavy attacks

## Execution 
So far I only found useful to have the following variables and signals:

- **Variables**
    - `animator`
    - `radar` (EnemyDetection Area2d)
- **Methods**
  - `animator()`
    - get_ function for the animator node, consumed by the FSMs
  - `radar()`
    - get_ function for the radar node, consumed by the FSMs
  - `internal_damage(dmg)'
    - take dmg parameter and send down emiting the `internal_damage` signal
- **Godot's Cycle Functions **
  - `_ready()`
    - create internal_damage signal


## Tree Structure
The player is a scene of it's own, and so it's kinematic body node is the root of the scene tree.

- Player (KinematicBody2d)
  - BattleBrain (Node)
    - SenseMachine (Node)
      - DetectEnemy (Node)
      - ChooseTarget (Node)
    - ActionMachine (Node)
      - Idle (Node)
      - Attack (Node)
      - TakeDamage (Node)
      - Counter (Node)
    - DamageMachine (Node)
      - Vulnerable (Node)
      - Invulnerable (Node)
  - EnemyDetection (Area2d)
    - EnemyDetetcitonArea (CollisionShape2d)
  - Sprite (AnimatedSprite)
  - Collision (CollisionShape2d)
  - Animator (AnimationPlayer)
  - DebugPanels (Control)
    - SenseMachine (Label)
      - Panel (Panel)
      - DebugText (Label)
    - ActionMachine (Label)
      - Panel (Panel)
      - DebugText (Label)
    - DamageMachine (Label)
      - Panel (Panel)
      - DebugText (Label)