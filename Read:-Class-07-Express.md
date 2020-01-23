# Express Routing

* Event driven system
1. `app.get('/thing', (req,res) => {})`
1. This is the same pattern we see in Vanilla JS, jQuery
1. ‘When a get event happens in our server, on “/thing”, run this function…’

* The Request Object
1. `(req,..)`
1. /:parameters<br>
`app.get('/api/:thing',...)` = `req.params.thing`
1. Query Strings<br>
`http://server/route?ball=round` = `req.query.ball`

* The Response Object
* `(..., res)`
* Responsible for sending data back to the browser
* Has methods like `send()` and `status()` that Express uses to format the output to the browser properly
Sends Headers:
1. Cookies
1. Status Codes

# Express Middleware

* What does it do?
1. A series of functions that the request “goes through”
1. Each function receives request, response and next as parameters
1. Types of middleware: Application and Route
1. Application Middleware<br>
* 1. Error Handling
* 2. Bringing in other routes
* 3. Applies Defaults
* 4. JSON, Body and Form Parsing
* 5. Runs on every request

* Route Middleware
1. Dealing with specific things for a route
1. Generally, things many routes would participate in
* 1. Are you logged in?
* 1. What is your IP?
* 1. Have we seen you here before?

* How can we take advantage?
1. Logging
1. Dynamic Model Loading
1. Browser, Location, User specific content
1. Consistent Data Transition/Modeling/Preparation (Pre-Render)