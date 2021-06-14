## Process

The `tick()` method is called on every computer tick. When making a custom process you should extend the `Process` class (or `NetworkProcess` if applicable) and override this method. Your code for the process should go here.

Processes are mostly valuable for two reasons: The first reason would be the ability to pin code to every call of `tick()` on a machine. When you add a process to a machine you now have the capability to easily run custom code on a machine at every call of `tick()`. The second of these reasons is the ability to customize networking responses. You can add a process and configure it to receive all traffic to a set port. Two processes can receive the same packet. Whenever a packet is received it will be delegated to the processes which request traffic from that port, and afterwards `tick()` will be called on that process and the available packets will be processed. 

## Process Interface

The process interface is a way to interact with and run processes automatically. When you make a process you must then add it to the process interface of the machine you want to run the process. This can be done with both a network component and a normal computer, but the class names are different.