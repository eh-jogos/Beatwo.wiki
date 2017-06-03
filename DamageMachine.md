## Introduction

The DamageMachine will be responsible to define whether the player is vulnerable or invulnerable, and when it is vulnerable, take the damage. 

My plan so far is to make the player invulnerable for some moments right after it finishes taking a beating, and also at the start of a counter movement. This way the player will always have priority when countering, even if countering during damage, and will also have a breathing room after a beating ends by itself.

It only needs two states: ***Vulnerable*** and ***Invulnerable***. Their relationship is pretty straightforward as well: 

![DamageMachine FSM Diagram](https://github.com/vandalk/2B-King-Of-The-Hill/blob/master/ProgrammingDiagrams/DamageMachine.png)

## Ideas
- make the invulnerable time for countering really small
- make the invulnerable time after taking a beating more generous

## Execution
The DamageMachine is very simple, it initiates the first state (Idle), delegates processing to the state, and provides a trasition method.

- **Variables**
  - `__state` - represents the current state the machine is on.
  - `player` - the entity this machine will work on.
  - `debug` - This particular machine's debugging panel
- **Mehtods**
  - `tansition_to(state)`
    - updates the `__state` variable to the state provided in the parameters 
    - updates the corresponding debug panel about the state change.
    - executes the new state's `enter(entity)` method.
- **Godot's Cycle Methods**
  - `_ready()`
    - `set_process(true)`
    - transition to initial state.
    - executes state's `enter(entity)` function.
  - `_process(delta)`
    - executes state's `update(entity,delta)` function.