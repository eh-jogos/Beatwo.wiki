## Introduction
The Counter should have the highest priority of all the actions, being able to interrupt both the attack and taking damage actions. The counter only works when there's an enemy attacking and the player should always hit it first, from whatever direction is the incoming attack.

## Ideas
  - should the counter start a slow motion for the enemies? 
  - counter only one enemy, or all simultaneous attacking enemies?
  - Add a vulnerable time period, during the "cooling off" period after a counter animation and before changing to idle ?
  - fills special bar?
  - slow downs time?
  - add special focus effects? zoom effects?

## Execution
As the attack state, the counter should also deal damage to it's target. From the counter state it can only go to the ***Idle*** state. While it can keep updating the counter and attack targets, it's kind of useless as it isn't capable of acting on them.

- **Variables**
  - `__parent`
  - `damage` export ?
  - `__targets`
- **Custom Methods**
  - `back_to_idle`
    - resets `__targets` inner variable
    - get's called at the end of every counter animation
  - `hit_target()`
    - called at some point during counter animation
    - execute a `take_damage` method inside target, or targets, passing `damage` variable as a parameter
- **State's Standard Methods**
  - `enter(entity, target)`
    - signal for counter animation
    - update `targets` variable with `target` parameter


