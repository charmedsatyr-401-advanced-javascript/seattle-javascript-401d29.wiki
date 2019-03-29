### Middleware

Middleware (also called `pre` and `post` hooks) are functions which are passed control during execution of asynchronous functions. Middleware is specified on the schema level and is useful for writing plugins and atomizing model logic.

### Mongoose
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware.
* Document middleware is supported for `validate`, `save`, `remove`, and `init` fuctions (note: init hooks are synchronous).
* Query middleware is supported for the following Model and Query functions: 
  * `count`
  * `deleteMany`
  * `deleteOne`
  * `find`
  * `findOne`
  * `findOneAndDelete`
  * `findOneAndRemove`
  * `findOneAndUpdate`
  * `remove`
  * `update`
  * `updateOne`
  * `updateMany`
* Aggregate middleware is for `MyModel.aggregate()`. Aggregate middleware executes when you call `exec()` on an aggregate object. 
* Model middleware is supported for `insertMany`.

#### Pre
`pre` middleware functions are executed one after another, when each middleware calls `next`. In mongoose 5.x, instead of calling `next()` manually, you can use a function that returns a promise. In particular, you can use `async/await`. Errors will not execute subsequent middleware.

#### Post
`post` middleware are executed after the hooked method and all of its pre middleware have completed. If your `post` hook function takes at least 2 parameters, mongoose will assume the second parameter is a `next()` function that you will call to trigger the next middleware in the sequence.

In mongoose, different types of middleware are executed in different orders.

### Express `router.param(name, callback)`
This method adds callback triggers to route parameters, where `name` is the name of the parameter and `callback` is a callback function that takes the parameters `req`, `res`, `next`, the value of `name`, and the name of the parameter. For example, when `:user` is present in a route path, you may use `router.param` to automatically provide `req.user` to the route or perform validations on the parameter input. The callback functions are local to the `router` on which they are defined.

A `param` callback will be called only once in a request-response cycle, even if the parameter is matched in multiple routes.