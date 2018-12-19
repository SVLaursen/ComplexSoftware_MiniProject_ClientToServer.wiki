For my part of the mini-project, I was assigned to create the skeleton of the single-user server, which would serve as the bedrock of our entire project.

In order to create the program, I used winsock to setup a simple socket connector which binds the socket to an ip address as well as a port.

The server works by utilizing functions like AF_INET, which designates which type of IP address is associated with the user. Afterwards 'hint' is used to help guid the program into binding the socket into a designated IP address and port to a specific socket, which at this time, is only a single user. The 'listen()' function is also used to indicate that it is passively awaiting communication from a incomming transmission, in this case, 'listening' for the socket, stored in SOMAXCONN.

All this is used as the foundation of what my other group members where tasked to do in order to create a server-based chat room, as they were to simple branch off from my existing code.
 
