# [Node.js event emitter explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
* Node.js core API is based on asynchronous event-driven architecture
* emitter objects from the EventEmitter class periodically emit events which call listener objects
1. exposes `eventEmitter.on()` function
* all functions attached to an event are called synchronously by default
1. listener function return values are ignored
1. `setImmediate()` allows running a task asynchronously
1. `process.nextTick()` defers execution until after the rest of the listener function executes

### Handling event calls in Node.js:
* `eventEmitter.on()` invokes the listener function upon each `emit`
* `eventEmitter.once()` invokes the listener function for only the first `emit`

# [Event-Driven Programming in Node.js](https://alligator.io/nodejs/event-driven-programming/)
EDP: A logical programming pattern used to avoid issues of complexity and collision

### Overview
* Every interaction with a webpage through its user interface, events happen
1. click on a button -> `click` event triggered
1. press a key -> `keydown` event triggered
* An Event Handler is a callback function called when an event is triggered
* A Main Loop listens for event triggers and alls the associated event handler for that event

### EventEmitter
Node.js provides `EventEmitter` to incorporate Event-Driven Programming
```
  const EventEmitter = require('events').EventEmitter;
  const myEventEmitter = new EventEmitter;
```
* third party libraries promise faster performance if the native module is ever a bottleneck
Example:
Call `userJoined` when the event is triggered
```
const EventEmitter = require('events').EventEmitter;
const chatRoomEvents = new EventEmitter;

function userJoined(username){
  // Assuming we already have a function to alert all users.
  alertAllUsers('User ' + username + ' has joined the chat.');
}

// Run the userJoined function when a 'userJoined' event is triggered.
chatRoomEvents.on('userJoined', userJoined);
```
Chat room triggers a userJoined event when a user logs in, using emit
```
function login(username){
  chatRoomEvents.emit('userJoined', username);
}
```