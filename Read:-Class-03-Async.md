# Hoisting

In Javascript, variable and function declarations get “hoisted” to top of your code before it runs. 

# The Event Loop

When the call stack pops its last function
* The Event Loop will check if any callbacks are in the callback queue
* If it finds a callback it will dequeue it from the callback queue and push it onto the call stack
When both the call stack and callback queue are empty
* The event loop will watch the callback queue for new callbacks
* When a callback is included it will immediately be dequeued and pushed onto the call stack

# File System I/O

The Node.js `fs` module gives Node.js programmer’s the ability to perform file system operations.
The `fs` module has the ability to Create, Read, Update, and Delete files using many different methods. Most methods on the fs module have synchronous and asynchronous implementations. Synchronous methods end in Sync, like `fs.readFileSync`, and asynchronous method’s lack the word Sync in their names, like `fs.readFil`e.

Node `fs` module utilizes async callbacks
* `fs-extra` utilizes promises


