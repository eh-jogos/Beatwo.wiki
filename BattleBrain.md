## Introduction.

I might really be over complicating things here, but it kinds of makes sense to me. I had this idea when I was learning about Finite State Machines on [Razvan's tutorial](https://razvanc-r.gitlab.io/tutorials/), and trying to adapt it to complex player characters like platformers who not only can walk and jump, but also crouch, push or shoot among other actions, as well as a way to organize code in different chunks, based on their purpose. 

So I though about a "Brain" Node, which would have different FSMs under it, each FSM focusing on one aspect of decision making necessary for this Brain, and then the "Brain" would be responsible for integrating the results of the FSMs calculations or decisions, and execute on it.

Usually the Brain will deal with processing, while the Machines will deal with the input. The brain does not need to deal with input directly. It's Machines are like it's sensorial organs, which will take input from the world and translate them into information for decision making.

Again, I have no formal training in programming, so I might be trying to reinvent the wheel here, or just over complicating something that has a simpler solution. It has been working for me and helping me learn, but if you have any suggestions or links where I can learn how to solve this in a simpler or more effective way, please do get in contact! I'm always open to learning!

## The logic behind the *BattleBrain*.

So I want to do a beat'em up with only two buttons, "Attack" and "Counter". The player won't move from his position as his objective is to protect that position (And I don't have buttons to include movement). Enemies can come from any direction, and more than 1 simultaneously. 

The player character will need a way to detect enemies in a range around itself, be able to automatically target and lock on on the closest enemy to be able to attack with a simple press of a button. It will also need to be able to sense incoming enemy attacks, warn the player about it, and react to them if a counter is successful. I'll divide this actions between two lists, the ones relative to attacking, and relative to countering.

When I press the "Attack" button:
1. Detect the position from where the enemy is coming from.
2. Lock on one enemy if there's more than one.
3. Attack and deal the damage.
4. It should not work while the player is in the middle of a counter.

When I press the "Counter" button, there are also other things to be sorted out:
1. If there's no incoming enemy attack, pressing Counter will do nothing.
2. If there are enemies in range, it must be constantly sensing (listening) to enemy attacks.
3. Once a enemy attack is detected, it must send a warning to the player.
4. If the Counter button is pressed during the time frame of this warning, then the Counter is successful. 

So How should I divide this actions among FSMs? Initially I thought about having two FSMs, one for Attacking and one for Countering. Then, while I was working out which states would go on which FSMs I though the player shouldn't be vulnerable on every state, I though it should be invulnerable when countering and when recovering from taking damage, but instead of coding whether the player is vulnerable or not on each state, I though of adding a third FSM to deal with damage and vulnerability/invulnerability.

But as I progressed on evaluating this Machines, I also hit on other problems, like: the player shouldn't be able to attack in the middle of a counter, but these states are on different machines, so I'd have to make these machine communicate with each other. Also, each machine had it's own states to "sense" the enemies, each in a peculiar way.

Maybe I was putting things together they shouldn't be. Maybe instead of a ***AttackMachine***, ***CounterMachine*** and ***DamageMachine***, I should have a Machine responsible for *Sensing* and targeting enemies, one for dealing with *Actions* (attack, counter...), and wouldn't need the ***DamageMachine*** anymore, as all actions where on only one FSM, making it easier to handle vulnerability by working on the conditions that should trigger a state change to the "TakingDamage" state and having a variable on the *BattleBrain* to say if the player is currently vulnerable or not.

But the old way also brought some interesting ideas. With the organization between Attack and Counter Machines, I couldn't change targets while attacking, I could only counter. I think that might be an interesting bit of gameplay, as in the player might have to stop attacking to be able to change targets and hit a more important enemy. I could also block the player from attacking when he is taking a beating, but still be able to counter. It would be interesting to maintain these ideas on the new model.

## Execution

The *BattleBrain* will provide `get_` and `set_` methods so the ***SenseMachine*** can update the targets and the ***ActionMachine*** can consume them. The ***ActionMachine*** will update it's current target, unless the active state is AttackTarget in which case it will do nothing, and deal with the input to decide what is the current action.

In the future it might be cool if the battle brain can monitor the status of the player and modify some things based on the  situation? Like increasing the rate the special bar fills up if health is low. That is something I'd like to do regardless of any of the Machines States, and it's something related to Battle Conditions, so it seems right up to the *BattleBrain's* alley.

So far, the main function of the *BattleBrain* itself is to hold or provide access for the machines to the status of the battle. 

- **Variables**
  - `attack_target`
  - `counter_target`
  - `vulnerable` intial value is `true`
  - `focused` initial value is `false`
- **Methods**
  - `get_attack_target()`
  - `set_attack_target(Node)`
    - only update target `if focused == false`
  - `get_counter_target()`
  - `set_counter_target(Node)`
  - `get_vulnerability()`
  - `set_vulnerability(status)`
- **Godot's Cycle Methods**
  - `ready()`

## Child FSMs

The treeview for the childs of the BatlleBrain will look like this:

* SenseMachine
    * DetectEnemies
    * TargetEnemies
* ActionMachine
    * Idle
    * AttackTarget
    * CounterTarget
    * TakingDamage
