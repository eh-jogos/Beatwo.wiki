## Introduction

The SenseMachine main purpose is always the same: evaluate the Battlefield. It doesn't have to "see" the whole battlefield, but just the area within reach of the player's attacks. If there is any number of enemies within reach, it must constantly determine which one is the closest, and which ones are about to attack.

It will have two states to do this job: ***DetectEnemy*** and ***ChooseTarget***. DetectEnemy is the one that will search for enemies in the range. Once it finds at least one enemy, it changes to the targeting state.

![SenseMachine FSM Diagram](https://github.com/vandalk/2B-King-Of-The-Hill/blob/master/ProgrammingDiagrams/SenseMachine.png)

## Execution
The SenseMachine doesn't need to take in inputs, only processing. As a FSM, it must have a method for transitioning between states. 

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