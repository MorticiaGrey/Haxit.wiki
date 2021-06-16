Attention! This may not make sense unless you've read [Getting Started](https://github.com/MorticiaGrey/Haxit/wiki/Getting-Started)! Proceed at your own risk

## Default Commands

### List of Default Commands

(More will likely be added later)

* [cat](https://github.com/MorticiaGrey/Haxit/wiki/cat)
* [cd](https://github.com/MorticiaGrey/Haxit/wiki/cd)
* [clear](https://github.com/MorticiaGrey/Haxit/wiki/clear)
* [connect](https://github.com/MorticiaGrey/Haxit/wiki/connect)
* [echo](https://github.com/MorticiaGrey/Haxit/wiki/echo)
* [edit](https://github.com/MorticiaGrey/Haxit/wiki/edit)
* [exec (or ./)](https://github.com/MorticiaGrey/Haxit/wiki/exec)
* [ls](https://github.com/MorticiaGrey/Haxit/wiki/ls)
* [mkdir](https://github.com/MorticiaGrey/Haxit/wiki/mkdir)
* [net](https://github.com/MorticiaGrey/Haxit/wiki/net)
* [ping](https://github.com/MorticiaGrey/Haxit/wiki/ping)
* [process](https://github.com/MorticiaGrey/Haxit/wiki/process-(command))
* [rm](https://github.com/MorticiaGrey/Haxit/wiki/rm)
* [sendpacket](https://github.com/MorticiaGrey/Haxit/wiki/sendpacket)
* [transfer](https://github.com/MorticiaGrey/Haxit/wiki/transfer)

### Initializing Default Commands

In order to initialize the default commands you must call the `initDefaultCommands()` method on a computer object, or call the method of the same name on a computers terminal instance. This must be done for every machine which you wish to have these commands, and this is an entirely optional step.

**Example:**

`Computer playerMachine = new Computer();`  
`playermachine.initDefaultCommands();`

## Creating Custom Commands

Creating a custom command is quite easy, simply a matter of first creating the object and then adding it to the registry(s) of the machines which you would like to be able to access it. In order to accomplish the first step of creating an object, you first want to create a new class which extends `Command`. Then, you will want to override the method `execute()`. This method will house the code to be called when the command is executed.

**Example:**

`public class CommandNameHere extends Command {`  
&nbsp;&nbsp;&nbsp;&nbsp;`public CommandNameHere(boolean active, String commandName, int privilege) {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`super(active, commandName, privilege);`  
&nbsp;&nbsp;&nbsp;&nbsp;`}`  

&nbsp;&nbsp;&nbsp;&nbsp;`@Override`  
&nbsp;&nbsp;&nbsp;&nbsp;`public void execute(Computer computer, ArrayList<String> args, ArrayList<String> flags) {`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// Code goes here`  
&nbsp;&nbsp;&nbsp;&nbsp;`}`  
`}`

In the above example I showcased the creation of a barebones custom command, and I will now outline it's various components. The class is named CommandNameHere, and all instances of this text should be replaced with the intended name of the command which is being created. The code you wish to execute should be put in the region labeled '// Code goes here'. In that method there are three parameters which can be freely used, the first is the computer. This parameter refers to the computer which the command will be operating on. The second and third parameters are lists of type string. Args refers to the arguments which may be passed to a command, for example 'ping 111.111.111' and Flags refers to the flags which may be passed to a command, i.e. '-a'.

**Adding Command to Machine:**

Now that you have made your class, it's time to make it executable. In order to add the command to a registry we must first create an instance of the class which we just made.

**Example:**

`CommandNameHere commandNameHere = new CommandNameHere(true, "commandnamehere", 0);`

This code will create an instance of your command which can be executed by the user by typing "commandnamehere" (without quotes) into the console. The first parameter, in this case true, determines whether or not the command can be executed at all. The second parameter sets the name of the command, or what has to be typed to execute it, and the third sets the level of privilege the player needs to execute the command. User profiles have a privilege level of 0 while root profiles have a privilege level of 1.

And now we can add the command to a machine! This, once more, is fairly simple. In order to add a command to the registry you simply call `addCommand()` on the desired computer object.

**Example:**

`playerMachine.addCommand(commandNameHere);`