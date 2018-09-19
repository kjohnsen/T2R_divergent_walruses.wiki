Welcome to the T2R_divergent_walruses wiki!

1. Description of your web API operations (login, register, join/create game): 8 points
    a. GET or POST, request body, response body, URL (query parameters if you have them)
* generic command pattern for all endpoints
* thus, they will all be POST method
* request body: parameters (server puts the command together, and because we are using a server interface, we don't need to include the command type)
* response body: success/failure, commands for client to execute, possibly an auth token in the header


2. Description of how you will keep the game list up-to-date: 7 points
3. Description of how you will use authentication: 5 points
* use a UUID as an auth token - stored on the client and in the database