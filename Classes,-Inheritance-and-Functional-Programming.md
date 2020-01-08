## Function Programming
     * Pure Code
         No Side Effects
         Same Results no matter the number it is run
         Return Value solely by what was passed into it, but 
          does not modify the results
     * Impure Code
         Relies on side effects
         Different output every execution
## Objects and Inheritance
     * Prototype-Based Inheritance
     * When methods or properties are attached to object's 
        prototype they become available for use on that object 
        and descendants
## Good Error Messages
     * Good Error messages generally contain the below so 
        issues can be fixed based on severity
        1. Timestamp
        2. Message of problem
        3. Cause of Problem
        4. Format
        5. Severity
     * Handing thrown errors is a good way to catch issues and 
      ensure that the functions are used correctly
     * Using try{} and catch{e}
### Error Cheat Sheet
Error - Generic
ReferanceError - An attempt made to access a variable that is not defined
SyntaxError - Javascript is not valid
TypeError - Provided argument was not the allowable type
SystemError NodeJS error that occurs when a system error has occurred
EACCESS - an attempt to access a file without the right permissions
EADDRINUSE - an attempt to start a server on a PORT that is already in use
ECONNREFUSED - a connection was deliberately refused by the target machine
ECONNRESET - a connection was forcibly closed by a peer
EEXIST - a file exists and the attempted action required that it didn’t
EISDIR - an action expected to act on a file but found a directory
EMFILE - too many files were open for your operating system to handle
ENOENT - an action expected a file, but did not find one
ENOTDIR - an action expected a directory, but found something else
ENOTEMPTY - an action expected an empty directory, but found one with data in it
EPERM - an attempt to do something that you currently don’t have permissions to do
EPIPE - an attempt to write data to a connection that had been closed
