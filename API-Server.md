## Express Router Parameters
* ex. to read parameters
app.get('/places/:city', (req,res) => {
  // req.params.city is now a readable value
})

* ex. to run middleware
app.get('/places/:city', getZip, (req,res) => {
  // req.params.city is read from the param
  // req.body.zip was grafted onto the request object by the getZip middleware
})

* ex. run middleware on every request
app.use(getZip)

* Middleware must run within 10 out of 15 of our routes.
 1. Either requires us to put it on all the routes and make it ignore the request
 2. or put this special middleware on every route
* Express allows us to run the middleware only when certain parameters are present

## Sub Documents in Mongoose
* Allows us the ability to use schema
 1. This functions something like children of an item, where we can call the parent item and utilize or add new items onto the child item, but will not effect the parent.

## Joining Data / Documents in Mongo
* populate() can join 2 collection
 1. Physically join using referance
 2. Virtual Population
  -Create a virtual field in a document pointed to a field
  -pre('find)
## Direct Population (References)
* Create Ref column and push() into the ref field with the _id

## Virtual Joins
* This join happens in real time but is slow
