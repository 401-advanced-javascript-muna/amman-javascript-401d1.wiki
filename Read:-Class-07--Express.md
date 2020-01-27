#  Express
## Express Middleware
* A series of functions that the request “goes through”
* Each function receives request, response and next as parameters
* Types of middleware: Application and Route

## Application Middleware
1. Error Handling
1. Bringing in other routes
1. Applies Defaults
1. JSON, Body and Form Parsing
1. Runs on every request

## Route Middleware
Dealing with specific things for a route
Generally, things many routes would participate in
Are you logged in?
What is your IP?
Have we seen you here before?
How can we take advantage?
Logging
Dynamic Model Loading
Browser, Location, User specific content
Consistent Data Transition/Modeling/Preparation (Pre-Render)
