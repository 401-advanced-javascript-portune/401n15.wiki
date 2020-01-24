## Express Routing
* Event driven system
 1. When running a app.get('/thing', (req, res) => {}) the function for /thing is run
* Request Object
 1. You can request object or other items also, if there was a thing object you can request it
* Response Object
 1. Response when getting or requesting an item, will send it back to the browser
 2. You can use status() to get the status code or to force a status code

## Express Middleware
* Is a series of function that the request completes
 1. Each receives a request, response, and a next as parameters
* Types of Middleware
 1. Application
  -Error Handling
  -Bringing in other routes
  -Applies Defaults
  -JSON, Body, and Form Parsing
  -Runs on every request
 2. Route
  -Dealing with specific things for a route
  -Generally, things many routes would participate in

## Modularization & Separation of Concerns
* Modularizing your code into chunks
* Each should do the things it is best at

## CRUD Operations with REST and Express
* Create app.post('/resource')
1. creates the resource collection
* READ app.get('/resource')
1. Reads the resource collection
* UPDATE app.put('/resource/:id')
1. Updates id in the resource collection
* DESTROY app.get('/resource/:id')
1. deletes the item

## Server Testing
* Avoid starting the actual server for testing
* Export server as a module in a library
* Use supertest to run your tests
 1. This will hit all your routes
 2. Eliminating your need for troubleshooting the server when problem arise
