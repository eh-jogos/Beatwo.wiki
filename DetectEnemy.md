## Introduction
The ***DetectEnemy*** state is responsible for keeping watch over the player's attack range. The attack range is a Area2d in the shape of a circle forming a perimeter around the player. Anything that's inside this perimeter, even if only partially overlapping should be in the reach of a player's attack. Once that line is crossed, the transition to ***ChooseTarget*** state is triggered.

## Execution
The State needs to be able to communicate with the Detection Area that is also the player's attack range. It must check for the existence of enemies in this area at every frame.

- **Variables**
  - `__parent`
  - `battle_brain`
  - `radar`
- **Custom Methods**
- **State's Standard Methods**
  - `enter(entity)`
    - signal animation to idle
    - updates radar to get the enemy detection area from the entity

  - `update(entity, delta)`
    - if there are any enemies in the area
      - go to ***DetectEnemy***
    - else
      - `BattleBrain.set_attack_target(Node)` as `Null` (?)
      - `BattleBrain.set_counter_target(Node)` as `Null` (?)

