Upon opening the program (as a user) the user is prompted to state the IP and port to connect to the server, as well as prompted to set a nickname.

The users nickname is then stored locally within the client, until a connection has been established between the user and the server. The nickname is then sent to the server along with every message, removing the need for the server to keep track of nicknames and IP's.

Both the users nickname and the entered IP address are stored as Strings, using the 'std' namespace. The port, however, is stored as an integer, as there are no symbols are letters in it, and space can be saved by doing it this way.

These values are simply inputted into the variables in the client, by using the getline command, specified to std:cin, meaning it will read the next line the user inputs into the console.

The above actions are put together in a single function that runs when the user starts up the program, called setupUser(). These prompts (for IP, port and name) will only progress to the next action, when the former aciton has been completed by the user inputting their response.