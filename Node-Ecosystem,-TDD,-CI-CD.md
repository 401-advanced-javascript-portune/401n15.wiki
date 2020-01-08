## Use Your Computer Like A Developer
  * Be careful about bad computer usage habbits specially organization of files

## File Naming Rules
  * Keep file names lower case
  * Use the '-' for files with multiple names
  * Files with the highest importance have first letter Uppercase
    Add important file names in the ReadME.md of your project

## NodeJS
  * Comprised of Javascript V8 runtime and the NodeAPI
  * Utilizes event loop vs asynchronous I/O's
  
## Package.json
  * Utilizes Name and Version of packages installed for the project
  * Used to automate the installation and set up of a project
  * Packages are placed in Dependencies section for standard production, Dev Production section for anything like testing 
    the frame work and for items not to be deployed on the live product.
  * Allows us to install dependencies without installing the items globally on our systems.

## Semantic Versioning
  * Node utilizes Semantic Versioning (semver)
  * Minor changes - compatible with the current API version (Production)
  * Major changes - not compatible with current API version
  * Allows us backward compatibility in a fail over scenario

## CommonJS Modules
  * Enable devs with the ability to organize their code into small files
  * Uses require with the relative path to the module 
  * Can not be co-dependant

## Test Driven Development
  * Mind set to create Small and Testable features
  * Validates the integraty of the new code
  * Three steps RED, Green and Refactor
  * RED
    1. During Planning of Code write tests then write code, tests should fail
  * Green
    1. Write your code to pass specifications, get passing elements
  * Refactor
    1. Re-write code to make cleaner, better memory optimization, and more readable

## Continuous Integration
  * Development process of merging individual features into a shared repo

## Continuous Delivery
  * Developing in short cycles
