Ports are an essential component of networking. A port in haxit is treated slightly differently to those in real like, but maintains a similarity.

Ports are used in Haxit to specify the process which incoming traffic will be directed to. For example, the `DefaultNetworkingProcess` uses the port 0 to direct any traffic sent to port zero it's way. Once this traffic is stored in the process' queue it can be used and manipulated however the process needs.

When initializing a port you're also required to set the protocols which the port will accept. Any data directed to this port which uses a protocol the port is not accepting will not be delegated to any process and will be simply ignored and deleted.