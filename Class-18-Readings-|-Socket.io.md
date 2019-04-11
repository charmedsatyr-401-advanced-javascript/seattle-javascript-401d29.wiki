### Socket.io 
Socket.io enables real-time bidirectional event-based communication. It works on every platform, browser or device. It is useful for instant messengers, push notifications, collaboration, and online gaming.

It's built on top of WebSockets API (Client side) and Node.js.

Socket.io keeps you have having to poll the server for changes, keep track of timestamps, etc., like you would with a LAMP application.

Socket.io works well with Express because it's easy to set up the routes.

##### Events
Sockets work based on events. There are some reserved events, which can be accessed using the socket object on the server side.

These are:
* `connect`
* `message`
* `disconnect`
* `reconnect`
* `ping`
* `join`
* `leave`

The client-side socket object also provides us with some reserved events, which include:
* `connect`
* `connecting`
* `connect_error`
* `connect_failed`
* `connect_timeout`
* `disconnect`
* `error`
* `message`
* `reconnect`
* `reconnecting`
* `reconnect_failed`

You can also create all kinds of custom events in Socket.io using `socket.emit`.

##### Namespaces
You can namespace your sockets, which means assigning different endpoints or paths.

The `/` (root) namespace is the default, but you can use custom namespaces.

With each namespace, you can define arbitrary channels that sockets can join and leave, called rooms. The `join` method handles the subscription, and `leave` handles buggering off.

##### Socket.io vs. WebSockets
The socket.io library adds the following features beyond standard webSockets:

1. Automatic selection of long polling vs. webSocket if the browser does not support webSockets or if the network path has a proxy/firewall that blocks webSockets.
1. Automatic client reconnection if the connection goes down (even if the server restarts).
1. Automatic detection of a dead connection (by using regular pings to detect a non-functioning connection)
1. Message passing scheme with automatic conversion to/from JSON.
1. The server-side concept of rooms where it's easy to communicate with a group of connected users.
1. The notion of connecting to a namespace on the server rather than just connecting to the server. This can be used for a variety of different capabilities, but I use it to tell the server what types of information I want to subscribe to. It's like connection to a particular channel.
1. Server-side data structures that automatically keep track of all connected clients so you can enumerate them at any time.
1. Middleware architecture built-in to the socket.io library that can be used to implement things like authentication with access to cookies from the original connection.
1. Automatic storage of the cookies and other headers present on the connection when it was first connected (very useful for identifying what user is connected).
1. Server-side broadcast capabilities to send a common message to either to all connected clients, all clients in a room or all clients in a namespace.
1. Tagging of every message with a message name and routing of message names into an eventEmitter so you listen for incoming messages by listening on an eventEmitter for the desired message name.