## Introduction
State to deal with receiving damage for the enemy. Will the enemy have "invulnerability" frames as well as the player?

## Execution
It will receive the amount of damage taken from the enemy attack, process that damage, and play the "taking a hit" animation. If the player takes another hit before this animation is over, it should re-enter this state. If it doesn't if should go back to idle immediately, maybe with some "agressiveness boost"?

- **Variables**
  - `__parent`
- **Custom Methods**
- **State's Standard Methods**
