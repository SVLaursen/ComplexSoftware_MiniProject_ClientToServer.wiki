It was my job to take the skeleton for the single user server and upgrade the code to work for multiple users. 

I commented out, and moved the code, that was used to wait for a single user connection, as well as wait for client to send data, out of the main function. This was no longer needed since the server was to be upgraded from single to multiple users. 

Instead of this, a section has been added to the code, that allows multiple clients to connect using the fd_set structure, the select() function, and three macros: FD_CLR, FD_SET, and FD_ZERO. 

When a new client connects, it is accepted and added to a list of connected clients, and sends a welcome message to the connected client.
It makes use of an if/else statement to check if the client is new or already connected. If already connected, the else statement runs another if/else statement to both recieve and send new messages from and to other clients. 

