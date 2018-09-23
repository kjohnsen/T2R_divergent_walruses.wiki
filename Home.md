Welcome to the T2R_divergent_walruses wiki!

English Write-ups:

1. Description of your web API operations (login, register, join/create game): 8 points
    a. GET or POST, request body, response body, URL (query parameters if you have them)
* generic command pattern for all endpoints
* thus, they will all be POST method
* request body: parameters (server puts the command together, and because we are using a server interface, we don't need to include the command type)
* response body: success/failure, commands for client to execute, possibly an auth token in the header


2. Description of how you will keep the game list up-to-date: 7 points

In order to keep the Game List up to date, we will use a poller and a command manager class. Whenever a player creates a new game, a command will be sent to the server to update the game list in the server model. This command will be executed on the Server Facade, and within the execution of the command, the Server Facade will call a method on the Client Proxy, which will create a command for all other connected clients and store that command in the Command Manager. The Command Manager will store these commands in a map that maps Client ID's or Auth Tokens to an array of commands for that client. Each client will have a Poller that will routinely poll the server for commands and receive the array of commands when needed. These commands will be executed on the Command Facade which will update the game list on the client when needed (if that command was in the array of commands).

3. Description of how you will use authentication: 5 points

When a client logs in or registers, the username and password will be stored in the server and assigned an auth token (using a UUID), which will be passed back to the client. Every time the client does something, they will pass the auth token as an identifier of who is performing the action. That will enable the server to respond immediately to that client, and then put corresponding commands in the command queue for the other clients playing the game.


Pattern Descriptions:

1. How did you use Facade Pattern and how does it benefit your design? (be specific and give
examples of how it helps which classes in what way): 10 points

We use the facade pattern by creating three classes: the UIFacade and the CommandFacade for the client and the ServerFacade for the server. Creating facades for the client model greatly simplify what the presenters have to do to interact with it and provides a single place for commands to be executed. An advantage of this method is that the facades as well as a CommandManager class on the server can all implement the same interface. The ServerFacade simplifies interactions with the server, and by implementing the same interface as the ServerProxy class on the client, the same methods can be called on it. That way the client can simply send a command to be executed on the ServerFacade without worrying about how it any other classes the ServerFacade depends on in performing that task.

2. Did you use the generic command strategy or use individual commands? Why did you
choose that strategy over the other?: 6 points

We are using the generic command strategy. We choose this strategy because of the way it simplifies and streamlines our web api operations. 