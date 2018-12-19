Based on the barebones server, a client was created that could interact with it. 
It was my job to make this barebones client, which would serve as a skeleton for the final client.

The client skeleton works by asking the user for an IP address and and a port number of the server that the user wishes to connect to. Once the IP and the port number has been put into the client, the client will then listen to the given IP and port to see if can connect to the server.

![Overview of Client-Server Connection](https://raw.githubusercontent.com/SVLaursen/ComplexSoftware_MiniProject_ClientToServer/master/ClientServerConnection.png)

If any of these connections fail, the client software will shut down and force the user to retry the connection by reopening the software.
Once a connection is established the client will then allow for sending and receiving messages between it and the server.

