### SenseAttack state
- enter
    - listens to signals of incoming attacks
    - when a incomming attack signal is fired, it identifies the source
    - It starts a timer for the reaction window of the identified attack.
    - listens to a signal indicating that there's no enemies on range, and goes back to idle
- input
    - If the counter button is pressed while there is at least one timer, it transitions to the Counter State.
    - Pass the quantity of open timers and counter each one? 