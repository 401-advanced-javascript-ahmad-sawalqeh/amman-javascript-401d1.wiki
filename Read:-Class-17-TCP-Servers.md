# Event Queues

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

# OSI Model

| Layer | Protocol Data Unit | Function |
| --- | --- | --- |
| Application | Data | Height Level APIs |
| Presentation | Data | Data translating, including encryption, character encoding, and compression |
| Session | Data | Manages a session though passing data back and fourth |
| **Transport** | Segment/Datagram | Reliable transmission of data between points on a network |
| Network | Packet | Managing the network through addressing, routing, and traffic control |
| Data Link | Frame | Reliable transmission of frames between to physical layer nodes |
| Physical | bit | transmission and reception of raw data streams over a physical medium |

# [TCP](https://www.ietf.org/rfc/rfc793.txt)

The Transmission Control Protocol (TCP) is widely used by application layer protocols in the Internet Protocol Suite. TCP creates a two way communication between two hosts and provides reliable, ordered, and error checked byte streams between the applications. TCP data transfers manage network congestion and use flow control to limit the rate a sender transfers data to guarantee reliable delivery. Each IP packet between the hosts carries a single TCP Segment. A TCP segment is made up of header and data sections.

### click here to know more about [TCP Handshakes](https://www.youtube.com/watch?v=xMtP5ZB3wSk)





