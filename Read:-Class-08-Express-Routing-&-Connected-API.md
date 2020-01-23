# Express Routing

Routes can be managed in separate modules from the main server, allowing us to extract that logic and wiring to be more topical.

How does this change the server’s role?

* index.js - Entry Point
* server.js - Hub, Exported Server
* models/categories.js, etc - Data Models
* routes/categories.js, etc - Routers and Handlers

# CRUD Operations with REST and Express

| Operation | Route |
| --- | --- |
| CREATE | `app.post('/resource')`|
| READ | `app.get('/resource')` |
| UPDATE | `app.put('/resource/:id')` |
| DESTROY | `app.get('/resource/:id')` |

### Route methods
`app.METHOD` and `app.all()`
### Route paths
uses path-to-regexp to match paths
Express Route Tester
### Route parameters
denoted with `:,` parameters are captured in an object accessed with the property `req.params`
### Route handlers
routes can provide multiple handlers, which act as middleware when used with `next()`
### Response methods
several methods with which to send a response to the client and terminate the request-response cycle
### `app.route()`
creates chainable route handlers
### `express.Router`
creates modular, mountable route handlers