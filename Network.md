## Using in Game

The network is usable in game, though it could do with some automation and fleshing out. The [net](https://github.com/MorticiaGrey/Haxit/wiki/net) command will be a general purpose command to measure network related data, but for now it's only capable of doing a portscan and listing the connected devices. There's also the [sendpacket](https://github.com/MorticiaGrey/Haxit/wiki/sendpacket) command, which as it sounds formats and sends a packet to a specified address.

## Using the API

The network API is made up of several classes which might be hard to understand. The nexus of them would be the `NetworkComponent` class, which serves as a utility to allow network devices to be made in a scenario without having to create a whole computer. This can be useful for making proxies, routers, or anything which needs network capabilities and not a full terminal and filesystem. The class can also be extended to create any kind of device with the capability to interact well with the game's network.

**Packet Class**

The packet class is what the game uses to transmit data between machines or other networked devices. To instance a packet you need to provide
your ip address, the receivers ip address, the port you want it to be received on, the port you want to send it on, the protocol the data is to be interpreted with, and the data itself in the format of a string. From there you can call the `send()` method on the packet.

**Network Class**

The network class is entirely optional and doesn't technically need to be used, but it can be helpful to organize networked devices. The network serves mostly as a list of the networked devices that are in it with some helpful features, like the device being able to access and store the network easily and built in methods to search the network and retrieve devices. The other feature you can use is that of the `connectedDevices` member of the `NetworkDevice` class. This is more limited in that you can store devices and they not have access to you or know that you have them saved, and you might find it harder to search the list and retrieve devices from it.