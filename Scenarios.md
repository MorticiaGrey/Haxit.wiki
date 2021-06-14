This will describe how to set up a scenario to play through as well as how to send them to others/use other peoples - remove this line later

If you haven't already check out [Getting Started]() for a beginners guide to scenarios

## How They Work

Scenarios are a large part of how programmers will interact with haxit. Scenarios enable the game to differentiate between "puzzles", so it's important to under stand how they work, at least in part.

When initializing a scenario you have to pass the players machine, a list of the enemy machines, and the name of the scenario. The name of the scenario is only displayed when the player is selecting one to play. The player machine is important because while the player could theoretically occupy any machine it's important to give designers control over what the player is capable of. The singled out player machine enables you to customize the computer by extending the class and making a wholly different object based on the standard computer, or simply customize the available commands.

Though the list is named enemyMachines they don't necessarily have to oppose the player, they could serve as the players external server or proxy or really anything. 

The way the scenario selects between machines to change which will be run. All objects generated will exist but only machines which are passed as part of a scenario and then chosen will be run. The method `Computer.tick()` is called after user input, and only passed machines will have that method called.

## Creating a Scenario