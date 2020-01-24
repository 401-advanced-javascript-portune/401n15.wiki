## OAUTH2.0
* Open standard for access delegation
* Serves as a way to give users the ability to grant application access to services
* Gives the application or service the ability to act as you, authenticate with the system and log into their services using this secure method.

## How Does It WOrk
* A Series of handshakes
* User is generally ask if it is OK to log in as them
 1. Spawns the "Login using XXXX" window and asks for permission to do so
 2. User allows this to happen
 3. Remote service sends a one-time code to the application
 4. Gets exchanged for a token at the remote service
 5. Once granted the application will be allowed to pass information

* Now the token is the user.

## Access Code
* Client needs to grant application permission
* Done through an <a> tag to take the user to the services authorization page
* Needs to pass the following information, these below are a part of the initial request
 1. response_type=code - server wants to receive an auth code
 2. client_id=<your client id> - tells which app the user is granting access to
 3. redirect_url=<your redirect url> - tells auth server which server endpoint to redirect to
 4. scope=<list of scoped> - tells the auth server what you want the user to give access to
 5. state=<anything you want> - place to store info to pass to your server

## Access Token
* User grants access to the application, server will redirect to a provided URI with a code whick will be exchanged for a token later through a POST request

 1. grant_type=authorization_code
 2. code=<the code your received
 3. redirect_uri=REDIRECT_URI - must be same as the redirect URI your client provided
 4. client_id=<your client id> - tells the authorization server which application is making the requests
 5. client_secret=<your client secret> - authenticated that the application is registered with the client_id
