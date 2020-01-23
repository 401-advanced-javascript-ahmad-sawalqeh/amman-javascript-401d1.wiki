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

# CRUD Operations with REST and Express

| Operation | Route |
| --- | --- |
| CREATE | `app.post('/resource')`|
| READ | `app.get('/resource')` |
| UPDATE | `app.put('/resource/:id')` |
| DESTROY | `app.get('/resource/:id')` |


# Server Testing

* Generally, avoid starting the actual server for testing
* Instead, export your server as a module in a library
* Then, you can use `supertest` to run your tests
1. This will hit your routes as though your server was running, without actually starting it
1. That’s one less thing to go wrong (eliminate variables when testing!)

* Additionally, you can wrap `superagent` in a module (the demo code created an `agent.js` module that does this)
1. Doing this, allows you set up a “mock” of this new agent module
1. Create a folder called `__mocks__` where the `agent.js` file is with an agent.js file in it
1. When you invoke `jest.mock()` on the agent file in your test, jest is smart enough to use that mocks version instead of the real one
1. Why is this cool? We can 100% fake every call to the API. Again – you don’t want your tests of the webserver to be dependent on the API running, so mock (fake) it, so that you are testing only the interface to the API, not the actual data
1. You test the data/veracity of the API when you write your API tests, not web server tests…





