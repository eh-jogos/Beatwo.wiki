## Introduction
This behavior will only happen once for the "lifetime" of any enemy. After all, any particular instance of enemies will only spawn once!

## Execution
Initially, I plan to take care of the spawning animation with an animation player. So all this state has to do is start the animation, and transition to ***Seek***

- **Variables**
  - `__parent`
- **Custom Methods**
  - `seek_player()` - called at the end of Spawn animation
    - transitions to ***Seek*** state
- **State's Standard Methods**
  - `enter(entity)`
    - send signal to start Spawn animation