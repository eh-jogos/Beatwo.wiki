## Introduction


## Execution


- **Variables**
- **Custom Methods**
- **State's Standard Methods**
  - `enter(entity)`
    - signal animation to attack
    - if no target, punch air
    - if target, send damage to it?
  - `input(entity, event)`
    - if no button pressed, goes back to DetectEnemy
    - if Attack Button Pressed, keep on combo.
    - An IDEA: have a variable indicating the next state. By default it's "DetectEnemy" but if Attack is pressed it becomes "AttackTarget". Every attack animation must have a callback to the state transitioning method, with this variable as argument, so if you change the variable, you can easily control the state being called.
  - `update(entity, delta)` 