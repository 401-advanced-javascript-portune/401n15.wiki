## Javascript Runtime
  * V8 is used by chrome and nodeJS
## Hoisting
  * Variable and runtime declarations get hoised to the top of code before it runs
  * First recognizes what is written, it must first hoist the variables and functions on top of the code to do this
## Call Stack
  * Functions that get put on top first are one ones that are currently being run, when completed they move down in order of operation.
  * This is referred to as popping
  * Unfortunately this means that only one function can be run at a time
## Callback Queue
  * Refer to the call stack
## Event Loop
  * In charge of dequeueing callbacks from the queue
  ### When call stack pops the last function
    * Event loop will check if any callbacks are in the queue
    * if it finds a callback it will dequeue and push it back onto the callstack
  ### When both the call stack and callback queue are empty
    * Will go into watch mode
    * if a callback is found it will immediately be dequeued 
## Javascript Callback Pattern
  * All async events will be handled using error first call backs
## Defining an Error First Callback
  * Callback - a function that is passed as an argument to another function
  *  Error First Callbacks - Signature of (err, result) => {}
    * First is reserved for the error (Null or Undefined)
    * Second is reserved for any successful response
## Javascript Promise Patter (Promises)
  * Allows you to execute some code and move on
  * Allows the code to take as long as needed to run
  * Always include a catch on the promise to handle any errors, remember uniformity
## File Systems I/O
  * FS module allows us to perform file system manipulation
  * Synchronous methods block all other JS from executing till it finishes
## Buffer
  * Built-in constructors for working with binary data also called raw data
## Asynchronous Testing
  * MochaJS, Jasmine and Jest support testing in Async code by giving us a callback to invoke when out assertions are done
  * Testing frameworks will treat any value passed into the done callback as an error
  * Done callback is not unnecessary in Jest, excpet we have expect.
## Mock Testing
  * When testing outside functionality, always populate mock data in cases where outside data is not available. So you can always check to make sure data supplied is viable when available.
