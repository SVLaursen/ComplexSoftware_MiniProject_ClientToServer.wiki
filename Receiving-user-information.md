I was tasked with making the server receive user information when a connection is established.

I first made sure that on a successful connection, the clients username will be sent to the server. Simultaneously, the server listens for a message from specifically the new connection. This is done in a do-while loop, as there is a chance the server listens before the client sends.

Once received, the server appends the username to a vector, which will at the very least already contain its own name ("SERVER"). Using a vector makes it easier to manage further down the line. 
With the server's name added at index 0, the index positions in the master fd_set's array of sockets will match the indexes of the names. As connections are made and closed, the vector of usernames is then updated concurrently.

In addition, I modified the greeting message to include the user's name, as well as server side prepending sent messages with the senders name. The server itself also locally prints when users connect or disconnects.