### Namespaces
Socket.IO allows you to “namespace” your sockets, which essentially means assigning different endpoints or paths.

The default namespace is `/` and can emit with the syntax `io.sockets.emit('hi', 'everyone');` or `io.emit('hi', 'everyone');`.

Each namespace emits a `connection` event that receives each Socket instance as a parameter.

You can declare a custom namespace with the syntax `const nsp = io.of('/my-namespace');`.

On the client side, you tell Socket.IO client to connect to that namespace:`const socket = io('/my-namespace');`

Within each namespace, you can also define arbitrary channels that sockets can `join` and `leave`.

Each Socket in Socket.IO is identified by a random, unguessable, unique identifier `Socket#id`.

Teardown is handled automatically when everyone leaves a room.

If you want to join a room from outside your Socket.io processes, look into `socket.io-redis` and `socket.io-emitter`.