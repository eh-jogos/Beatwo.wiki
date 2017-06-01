# Battle Brain
## Introduction.

I might really be over complicating things here, but it kinds of makes sense to me. I had this idea when I was learning about Finite State Machines on [Razvan's tutorial] (https://razvanc-r.gitlab.io/tutorials/), and trying to adapt it to complex player characters like platformers who can no only walk and jump, but also crouch, push or shoot among other actions, as well as a way to organize code in different chunks, based on their purpose. 

Again, I have no formal training in programming, so I might be trying to reinvent the wheel here, or just over complicating something that has a simpler solution. It has been working for me and helping me learn, but if you have any suggestions or links where I can learn how to solve this in a simpler or more effective way, please do get in contact! I'm always open to learning!

## The logic behind the Battle Brain.

So I want to do a beat'em up with only two buttons, "Attack" and "Counter". The player won't move from his position as his objective is to protect that position (And I don't have buttons to include movement). Enemies can come from any direction, and more than 1 simultaneously. 

The player character will need a way to detect enemies in a range around itself, be able to automatically target and lock on on the closest enemy to be able to attack with a simple press of a button. It will also need to be able to sense incoming enemy attacks, warn the player about it, and react to them if a counter is successful. I'll divide this actions between in two lists, the ones relative to attacking, and relative to countering.

When I press the "Attack" button there are several things that have to be sorted out:
1. Detect the position from where the enemy is coming from.
2. Turn the player in to face the enemy.
3. Attack and deal the damage.
4. It should not work while the player is in the middle of a counter.

When I press the "Counter" button, there are also other things to be sorted out:
1. If there's no incoming enemy attack, pressing Counter will do nothing.
2. If there are enemies in range, it must be constantly sensing (listening) to enemy attacks.
3. Once a enemy attack is detected, it must send a warning to the player.
4. If the Counter button is pressed during the time frame of this warning, then the Counter is successful. 

So I though about having three FSMs to deal with this steps. One to focus on Detecting, Locking on Targets and working out when attacking is or isn't available, another focusing on sensing enemy attacks and reacting to them. And a third one to deal with damage, as the player should only take damage during the actions where it's vulnerable, and some actions should make it invulnerable. 

## AttackMachine
The AttackMachine FSM would have only three states: DetectEnemy, AttackTarget and TakingDamage. While no button is pressed the state is on DetectEnemy, and it is constantly monitoring the player range to see if any enemies cross this area, and if more than one enemy is on this area, sort out witch is the closest one. 

Once the attack button is pressed, it changes state to "AttackTarget" while locking on the closest enemy and dishing out attacks and damage! But while it's in "AttackTarget" it can't "DetectEnemies" until the player stops attacking or until the enemy either dies or is thrown out of range.

If it get's attacked during any of these states, it's interrupted and goes to "TakingDamage".

### DetectEnemy state
- enter
    - signal animation to idle
- input
    - listens to the attack button. If it's pressed => AttackTarget (sending current target with it?)
- update
    - listens to Enemy Detection Area.
    - gets list of enemies within range
    - rank them by proximity
    - define the closest one as the current target.

### AttackTarget state
- enter
    - signal animation to attack
    - if no target, punch air
    - if target, send damage to it?
- input
    - if no button pressed, goes back to DetectEnemy
    - if Attack Button Pressed, keep on combo.
    - An IDEA: have a variable indicating the next state. By default it's "DetectEnemy" but if Attack is pressed it becomes "AttackTarget". Every attack animation must have a callback to the state transitioning method, with this variable as argument, so if you change the variable, you can easily control the state being called.

### TakingDamage state
- enter
    - signal "recover" animation
    - calls TakeDamage() method, with the value passed by the attack
    - sets a timeout to go back to "DetectEnemy"?
    - stays on TakingDamage if enemy isn't done attacking?
    - triggers short invulnerability on the way out? (exit method?)
    - you're not able to attack on this state, but you're able to counter. (Easier Counter? Recover life if you counter while recovering?)

### Disabled state
- enter
    - stops the player from going to idle, TakingDamage or AttackTarget while countering
    - once counter animation is off, goes to idle
    - trigger invulnerability on the way out?

## CounterMachine

### Idle state
- enter
    - deactivates input?
    - listen to some signal indicating that enemies have gotten in range of attacking and transitions to SenseAttack

### SenseAttack state
- enter
    - listens to signals of incoming attacks
    - when a incomming attack signal is fired, it identifies the source
    - It starts a timer for the reaction window of the identified attack.
    - listens to a signal indicating that there's no enemies on range, and goes back to idle
- input
    - If the counter button is pressed while there is at least one timer, it transitions to the Counter State.
    - Pass the quantity of open timers and counter each one? 

### Counter state
- enter
    - signal "counter" animation according to position(s) of attacker(s)
    - once animation is over, if there's still enemies on range, go to SenseAttack, if not, go to Idle.
    - fills special bar?
    - slow downs time?
    - add special focus effects? zoom effects?
    - signal AttackMachine to go to "disabled"?

## DamageMachine
### Vulnerable
- enter
    - setup to listen to attacks taken and take the damage
    - setup to listen to signals that will transit it to invulnerability
- takeDamage()
### Invulnerable
- enter
    - deactivates listening for damage
    - play invulnerable animation
    - transits to Vulnerable once the animation ends