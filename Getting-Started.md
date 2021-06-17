This page will walk you through setting up a basic scenario and then playing through it. Please keep in mind throughout that there's [Documentation](https://github.com/MorticiaGrey/Haxit/wiki/Documentation) of everything so if you ever don't know what something does you can check there and it might help to clarify. Failing that, there's a [Discord Server](https://discord.gg/RKUXN9k9wQ) available where people would likely be willing to help out!

## Setting up Your Environment

**Note:** This game is mostly intended for programmers. You can play the game without being one, but it might more difficult. At the moment you need to modify code to an extent in order to make scenarios or load other people's and while this might change in the future for now it's important to know how to edit code to some extent.

This game is programmed in java and it's recommended to be at least slightly familiar with java as well as have an IDE. I use Intellij, but anything can be used.

The code can easily be downloaded by using `git clone [url]` or clicking the download button on the github. Once downloaded it can be edited by opening it as a project in your IDE. Alternatively you can download the jar and import as a library. And finally, if you aren't going to be adding any scenarios or editing the code, you can download the jar by going to the releases on the github and executing it will allow you to play. The jar can be executed with the command `java -jar Haxit.jar`, but keep in mind it has to be executed with jdk 11.

## Creating a Basic Scenario

**Note:** The username and password for root are both `root` by default so be sure to change it.

This section will deal with the creation of a simple scenario. To be more specific, it will walk you through one of the default scenarios (The first one, 'Default Scenario 1' to be exact) which comes with the game and hopefully give you a basis upon which to create your own scenarios.

The full code for this scenario can be found [here](https://pastebin.com/90gchVJB).

Scenarios don't have an inherent goal, it could be anything from 'Hack this specific computer' to 'Steal the data off of this secure network', each one is a sandbox of your own design and creation. For this example, we will use a relatively simplistic model of two computers which are in the same network. The object of the scenario will be for the player to gain access to the second computer in the capacity of being able to execute commands.

In order to accomplish this, we must first create the computer objects and the network object before adding both machines to the network. Then we will configure the ports on the second machine to be receptive to commands sent on port 5 with protocol 0. It will also be possible to execute commands on the computer by transferring to it using the [transfer](https://github.com/MorticiaGrey/Haxit/wiki/transfer) command.

The lines:

`Computer playerMachine = new Computer();`  
`Computer enemyMachine = new Computer();`  

`playerMachine.initDefaultCommands();`  
`enemyMachine.initDefaultCommands();`  

Will first initialize our machines before setting them to having the default commands. More can be read about commands [here](https://github.com/MorticiaGrey/Haxit/wiki/Commands). Next we will initialize the network and add the machines to it.

`Network network = new Network();`

`network.addDevice(playerMachine);`  
`network.addDevice(enemyMachine);`

Now we'll configure the ports of enemyMachine. More can be read about ports [here](https://github.com/MorticiaGrey/Haxit/wiki/Ports), but in synopsis ports are a place which a processes send and receive traffic from. In this instance we will configure port 5 to accept instructions, the data can be coded as an instruction by marking the packet as protocol 0. When the enemy machine receives a packet on this port it will execute the data as a command. More can be read about packets [here](https://github.com/MorticiaGrey/Haxit/wiki/Packets).

`enemyMachine.networkInterface.ports.add(new Port(5, new int[]{0}));`

Finally, we have to register the scenario we just created. This is usually done by calling `ScenarioRegistry.registerScenario()`, but in this case we only need to call `registerScenario()` because this code is located in the `ScenarioRegistry` file.

`registerScenario(new Scenario(new Computer[]{enemyMachine}, playerMachine, "Default Scenario 1"));`

This line is simultaneously creating a new `Scenario` object and calling the function `registerScenario` with it. The parameters passed to create a new scenario are, in order, a list of the machines which the player will interact with, the machine the player plays with, and the name of the scenario. It is also possible to pass a list of network components which operate outside of a computer object. Here we initialize the scenario with a list of only the established enemy machine the established player machine before making it available to play. And that's it! The scenario is finished! From here you can read through the solution to and details of playing this scenario, or read more about the process of creating scenarios [here](https://github.com/MorticiaGrey/Haxit/wiki/Scenarios).

## Playing Through Your Scenario

Now to play through our little demo scenario. Stop here if you would like to figure it out on your own, but first read through the default commands listed [here](https://github.com/MorticiaGrey/Haxit/wiki/Commands) to gain an idea of how things work.

Upon launching the program you will be greeted with a prompt asking you to select one of the scenarios available. Select the one which we just created. At this point you should have entered the terminal of the player machine.

The command `net` has many uses, but for our purposes we'll want the `-l` and `portscan` options. `net -l` will list all of the devices which are visible to the machine, that is both those connected by a network and those which are directly connected. `net portscan [ip]` which list the available ports of the specified ip and what protocols they accept. This is subject to change and will likely be improved upon.

In order to solve this you will first want to call the command `net -l`, and probably `net portscan` if you didn't already know what port is open to what protocol.

Now we'll have to find a way to take advantage of the open port. This can be done with the command `sendpacket`. (sendpacket)[https://github.com/MorticiaGrey/Haxit/wiki/sendpacket] is used to format a packet and send it to a specified ip. The format of the command is `sendpacket [ip] [port the packet will be received on] [port packet will be sent on] [protocol] [data]`. We can send a command to the enemy machine with the command `sendpacket [ip] 5 5 0 [command]`.

And you're done! You have successfully gained access to the enemy machine!