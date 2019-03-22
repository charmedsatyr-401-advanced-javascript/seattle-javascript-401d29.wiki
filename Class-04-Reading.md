### Buffers
Buffers are streams of binary data.

The Node.js `buffers` module provides a way of handling streams of binary data.

The `Buffer` object is a global object in Node.js, and it is not necessary to import it using the `require` keyword. 

It was introduced to make it possible to interact with octet streams in the context of things like TCP streams and file system operations.

Buffers basically collect data from streams until they're able to be processed. They're an important part of asynchronous programming.

`Buffer` has many built-in methods that make it easier for humans to manipulate buffers.