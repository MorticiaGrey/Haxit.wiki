This page will have sections detailing the basics of both playing the game and the creation of scenarios - Remove this line later

This page will walk you through setting up a basic scenario and then playing through it. Please keep in mind throughout that there's [Documentation]() of everything so if you ever don't know what something does you can check there and it might help to clarify. Failing that, there's a [Discord Server]() available where people would likely be willing to help out!

## Creating a Basic Scenario

This section will deal with the creation of a simple scenario. To be more specific, it will walk you through one of the default scenarios (The first one, 'Default Scenario 1' to be exact) which comes with the game and hopefully give you a basis upon which to create your own scenarios.

The full code for this scenario can be found [here]().

Each scenario doesn't have an inherent goal, it could be anything from 'Hack this specific computer' to 'Steal the data off of this secure network', each one is a sandbox of your own design and creation. For this example, we will use a relatively simplistic model of two computers which are in the same network. The object of the scenario will be for the player to gain access to the second computer in the capacity of being able to execute commands.

In order to accomplish this, we must first create the computer objects and the network object before adding both machines to the network. Then we will configure the ports on the second machine to be receptive to commands sent on port 5 with protocol 0.

The lines:

`// Init machines`  
`Computer playerMachine = new Computer();`  
`Computer enemyMachine = new Computer();`  

`// Commands`  
`playerMachine.initDefaultCommands();`  
`enemyMachine.initDefaultCommands();`  

Will first initialize our machines before setting them to having the default commands. More can be read about commands [here]().

## Playing Through Your Scenario