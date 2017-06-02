The SenseMachine main purpose is always the same: evaluate the Battlefield. Id doesn't have to "see" the whole battlefield, but just the area within reach of the player's attacks. If there is any number of enemies within reach, it must constantly determine which one is the closest, and which ones are about to attack.

It must have two target variables, one for attacks and one for counter. They will be updated according to the states calculations. It also needs to hold a variable to get the player node and pass it along as the entity for the states calculations.

The SenseMachine doesn't need to take in inputs, only processing. As a FSM, it must have a method for transitioning between states.