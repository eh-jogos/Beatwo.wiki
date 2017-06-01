## DetectEnemy state
- ### enter
    - signal animation to idle
- ### input
    - listens to the attack button. If it's pressed => AttackTarget (sending current target with it?)
- ### update
    - listens to Enemy Detection Area.
    - gets list of enemies within range
    - rank them by proximity
    - define the closest one as the current target.

