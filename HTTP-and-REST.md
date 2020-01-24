## HTTP
* Hyper Test Transfer Protocol
* Stateless request-response application layer protocol
* Client-server computing model
* Clients are hosts that make requests to a service

## HTTP Requests
* Formatted in text and transferred using TCP
* First Line contains Method, URL and HTTP Version

HTTP Method	Request Has Body	Response Has Body	Safe	Idempotent	Cacheable	Function
GET	No	Yes	Yes	Yes	Yes	Retrieve a resource
HEAD	No	No	Yes	Yes	Yes	Like GET but headers only
POST	Yes	Yes	No	No	Yes	Create a resource
PUT	Yes	Yes	No	Yes	No	Update a resource
DELETE	No	Yes	No	Yes	No	Delete a resource
CONNECT	Yes	Yes	No	No	No	Create TCP/IP tunnel
OPTIONS	Optional	Yes	Yes	Yes	No	Returns supported methods for a URL
TRACE	No	Yes	Yes	Yes	No	Echos retrieved request
PATCH	Yes	Yes	No	No	No	Partial modification of resource

* Safe methods should never be used to change server side

## HTTP Response
* Also formatted in Text and transmitted using TCP
* Contains HTTP Version, Status COde and Status Message

# REST
* Representational State Transfer
 1. Reference, Manipulate and Transfer
* Performing CRUD operations over HTTP
 1. http:// - Protocol/Scheme
 2. api.server.com - Domain or Server
 3. /api/v1 - API Endpoint
 4. /people - The Resource (This identifies a collection)
 5. /people/12345 - A more specific resource: ex. the person with id 12345

REST Method	CRUD Operation	Function
GET	READ	Retrieve 1 or More Records
POST	CREATE	Create a new record
PUT	UPDATE	Update a record through replacement (Put it back)
PATCH	UPDATE	Update a record (just the parts that changed)
DESTROY	DELETE	Remove a record

# REST Documentation
* Standard for documenting REST API's, now Open API (Formally Swagger)
* Allows Dev's documentation on how to use.

