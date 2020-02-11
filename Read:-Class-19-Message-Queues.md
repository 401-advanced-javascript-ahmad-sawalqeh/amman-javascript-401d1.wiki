## Namespaces

Socket.IO allows assigning socket routes/paths known as namespaces
* introduces separation of communication channels and resources
* defaults to '/' namespace by default for both clients and servers
* define custom namespaces with of -- e.g. io.of('/my-namespace')

## Rooms
Within a namespace, arbitrary channels may be defined<br>

* sockets can `join` and `leave`
* default: each socket automatically joins a room identified by a random, unguessable, unique `Socket#id`
* on disconnect, each socket automatically leaves all channels

## Remote connections
To emit events to sockets in Socket.IO namespaces / rooms from outside the context of your Socket.IO processes:

* socket.io-redis
* socket.io-emitter