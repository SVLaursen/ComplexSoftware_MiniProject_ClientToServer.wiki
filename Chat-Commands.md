# Chat Commands
Users are able to use a few commands in the chat. To indicate that the user wants to use a command, they need to start their chat message with a forward slash ("/").
When the server receives a message, it looks to detect whether the first character in the message is a forward slash. If it is, it then compares the message to predefined strings in a map of command strings, and using a series of if-statements, determines if the id of the command, as found in the map, matches the one the if-statement requires. It then executes the command by executing the code in the if-statement block.

## Away From Keyboard
The Away From Keyboard command "/afk" lets the server know that the user is Away From Keyboard, and sends a message to the other clients letting them know that the user is away.
When the server receives the command message, it will print a message to the console letting an administrator know that the user is away from keyboard. It then sends a message to the other users making them aware of the same thing.

## Back
The /back command lets the server and other clients know that the user has returned.
The /back command works in the same way as the /afk command.

## Refresh
The /refresh command refreshes the chat window and sends a message to the other clients that the user has refreshed the chat client, letting them know that they can see their latest message.
The /refresh command is executed client side instead of server side. Because of the way the software handles message send-receive, a client might need to update without sending a message. This is done by simply sending a message that lets the other clients know that the user updated the chat window. This way, by sending a message, the client window should update and receive any new messages.

## Disconnect
The /disconnect command disconnects the client from the server by dropping the socket that the client is connected to.