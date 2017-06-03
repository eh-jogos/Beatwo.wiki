## Introduction
The ActionMachine, as it name says, will handle Battle Actions. These can actually be actions by the player, like attacking and countering, or reaction, like Taking Damage after being attacked.

It's states are mostly self-explanatory and will be the following: ***Idle***, ***Attack***, ***Counter***, ***TakeDamage***.

As for their relationship, here is a diagram: 

![ActionMachine Finite State machine Diagram](https://github.com/vandalk/2B-King-Of-The-Hill/blob/master/ProgrammingDiagrams/ActionMachine.png)


## Execution
The ActionMachine is very simple, it initiates the first state (Idle), delegates input and processing to the state, and provides a trasition method.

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
    - `set_process_input(true)`
    - `set_process(true)`
    - transition to initial state
    - executes the new state's `enter(entity)` method.
  - `_input(event)`
    - delegates input to state's `input(entity,event)`
  - `_process(delta)`
    - delegates process to state's `update(entity,delta)`