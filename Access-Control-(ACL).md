## Access Controls
* Selective restrictions of resources
* Act of limiting access or actions based on permission level

## Application Flow and Access Control
* Varying degree of access based on user type and UI requirements, normally role based 
* For example below
 1. Admins - you may think need full access to all the resources, but there are many different admin roles. Some may only need access to read specific processes while others may need to change those same processes.
 2. Editor - May need to Create, View, Edit and Delete existing data. But may not need to change permission levels or add and remove user accounts
 3. Guest - Would likely have view only permissions
 4. Standard User - May need to only read data, and edit their own items but will likely not have permissions to edit anything important

* All these different user types will have to be handled on both the front end and the back end of your stack

## Back End (API Layer)
* Manage the login cycle with the front-end application
* Maintain the User’s database
* Maintain roles for each user
* Authenticate users (basic and bearer)
* Create, manage, and apply Role Based Access Controls
* Maintain and reference their capabilities, based on their role
* Restrict access to features (like routes) based on capabilities
* Express Middleware could be used to restrict access to routes
* Mongoose Middleware/Hooks could be use to restrict access to business logic

## Front End (Client Layer)
* Initiate the login process
* Store login tokens as cookies
* Manage login state, capabilities
* Control physical & visual access (hide/show/alter) to components based on RBAC rules
* Alter behaviors based on RBAC rules