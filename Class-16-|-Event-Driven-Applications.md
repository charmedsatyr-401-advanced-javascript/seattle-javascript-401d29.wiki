### Emitters
Node.js has objects called `emitters` that periodically emit events that cause listener objects to be called.

All objects that emit events are members of `EventEmitter` class and expose an `.on()` method that allows one or more functions to be attached to named events emitted by the object.

When the `EventEmitter` object emits an event, all of the functions attached to that event are called synchronously.

A listener can be invoked only once using the `.once()` method or every time with the `.on()` method.

### Event-Driven Programming
Event-driven programming is a logical pattern that can confine our programming within to avoid issues of complexity. 

We know about events from using a browser: `click` and `keydown` events. These events are associated with functions that are executed in response. A Main Loop listens for event triggers and calls the associated event handler.

Node.js natively includes an event emitter that takes an event and a callback function.

We can remove a listener with methods like `removeListener` or `removeAllListeners`. For this reason, it's better to name callback functions rather than leaving then anonymous.

It's important not to nest our events, or they're hard to test, and it's hard to figure out when what is being called.

OOP is a good combination with event-drive programming. By registering event listeners, we can just let our objects behave as they want, without triggering other functions, and have something else process the information if it cares/has been told to.