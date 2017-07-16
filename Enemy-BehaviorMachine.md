## Introduction

The Enemy *ActionMachine* will take care of the Enemy Behavior. It's behavior could be described in 3 phases. The first being **spawning**, which will happen only once for each enemy. The second phase should be **seeking**, which will happen right after **spawning**, or whenever the player is outside of the enemy's attack reach. 

While **seeking**, the enemy has to find and travel the closest course to go back to the player. When the player is in it's attack reach, the enemy goes into **battle** behavior. How the enemy will **battle** depends on it's aggressiveness (personality), and general conditions of the battle (If it's being targeted, if the player is low or high on health, if the player is taking a beating or not, if there are more enemies to tag team the player or if the enemy is alone, etc.. I'll have to think hard about how this will work and probably prototype a lot!)

![BehaviorMachine Programming Diagram](https://github.com/vandalk/Beatwo/blob/master/ProgrammingDiagrams/Enemy_BehaviorMachine.png)

## Planning
Since all this is really new to me, I want to start implementing it in parts.

I'll start with spawning the enemies right into the player's reach, so that I only need to deal with the **battle** phase of the enemy AI. This is the most important one gameplay wise and it's what needs to work best to make combat interesting and fun. It's also the part where I have a little more idea on how to make it work.

After I have at least a functional version of combat, and it's at least a bit fun, I'll start implementing the **seeking** phase. This will be a challenge, specially in making the enemies interact with themselves, so that they can collide without harming themselves when moving and taking positions (as well as not taking the exact same position?) but also collide in a harmful way when a thrown enemy hits another enemy.

Later, when I start implementing the animations, I'll worry about balancing the combat.

## Execution
As this will be an AI State Machine, it will not take any direct inputs. It will be mostly responsible for delegating and transitioning states.

- **Variables**
  - `__state` - represents the current state the machine is on.
  - `actor` - the entity this machine will work on.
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
