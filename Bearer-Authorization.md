## Bearer Authentication
* Following Signin attempt OAuth or Basic Authentication the service will return a Boolean to grant or deny access
* We can use Bearer Tokens (Vs sending UAP from the client to the server everytime the user want to do something or going through the long process of OAuth auth)
* Bearer Tokens are encoded JSON Objects that contain just enough information to re authenticate a client or user 
* These tokens are sent only after a sucessful log in from OAuth or Basic Auth.
* Clients then need to make every request from then on using the below in the header
 1. Authorization: Bearer encoded.jsonwebtoken.here
* In express this can be done in middleware in conjunction with the user model

## JSON Web Tokens
* Open Standard that defines a compact way for securely transmitting info between servers and clients
* Can be trusted because it is digitally signed
* Signed using HMAC Algo and a Pub/Priv key pair using RSA or ECDSA Encryption
* Signed token can verify the integrity of the transmitted data and will not allow the authentication if altered in any way
