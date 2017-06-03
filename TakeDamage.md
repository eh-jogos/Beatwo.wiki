## Introduction


## Execution


- **Variables**
- **Custom Methods**
- **State's Standard Methods**
  - `enter(entity)`
  - `input(entity, event)`
  - `update(entity, delta)` 

## Ideas
  - signal "recover" animation
  - calls TakeDamage() method, with the value passed by the attack
  - sets a timeout to go back to "DetectEnemy"?
  - stays on TakingDamage if enemy isn't done attacking?
  - triggers short invulnerability on the way out? (exit method?)
  - you're not able to attack on this state, but you're able to counter. (Easier Counter? Recover life if you counter while recovering?)
