Welcome to the T2R_divergent_walruses wiki!

English Write-ups:

1. Description of your web API operations (login, register, join/create game): 8 points
    a. GET or POST, request body, response body, URL (query parameters if you have them)


/user/login
URL Path: /user/login
Description: Logs in the user and returns an auth token. HTTP Method: POST
Auth Token Required: No
Request Body:
{
 "userName": "susan", "password": "mysecret"
// Non-empty string // Non-empty string
}
Errors: Request property missing or has invalid value, Internal server error Success Response Body:
{
"authToken": "cf7a368f", "userName": "susan", "personID": "39f9fe46"
}
Error Response Body: {
“message”: “Description of the error” }


/excmd

URL Path:


Our web API operations all use the command pattern. Thus, we will only have one API url called "/excmd" with no url parameters. When the user clicks "login", "register", "create game", or "join game" on the view, Our UIFacade calls the ServerProxy which will build the command with the referenced method and sends it to the server. Because the command object is contained in the request body, all of our api calls will be POST.

When the server receives the command object, the command handler calls execute and the referenced method in the command object is called on the server side. After executing the method, the handler will build the response and send it back to the client communicator. This response contains a success/failure message and commands to execute on the client side.

After getting the response from the ServerProxy, Our UIFacade will then call execute on the commands that are returned in the response body (which contain the commands for that specific client). Calling execute will then call the appropriate method on the command facade, which will then change the model. Once the model is changed, the observing presenter classes will change the view. 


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

We are using the generic command strategy. We choose this strategy because of the way it simplifies and streamlines our web api operations. Furthermore, because both the ServerProxy and the ServerFacade implement the IServer class, they will have the same methods. This eliminates any risk that the ServerProxy will call a nonexistent command. 