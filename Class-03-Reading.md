### Callbacks
Callbacks allow data to be processed when it's available without blocking other processes in the mean time. The JavaScript event loop makes this possible--items triggered in the stack are shifted onto a separate queue to complete, then returned to the stack once they've finished (there might be a step on a server somewhere, as well).

### Async
However, there are more modern ways (featuring better syntax and possibly more efficiency under the hood) to resolve values asynchronously. Promises and async function expressions are among these and allow you to program in chunks rather than in a nested function.

### Testing
Small chunks of code are easier to test than nested functions, in additional to being preferred by functional programming. Libraries like Jest feature a number of different tools to help you test asynchronous functions or mock the behavior of other, hard-to-test integrations like callbacks.