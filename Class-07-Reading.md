### Express 4.0 Router
Express 4.0 includes a `Router` that provides routing functionality but isn't an actual server. Basic routes can be set using `express.Router()` or `app.route()` and added to the application with something like `app.use([...path], router)`. Route middleware can be implemented with `router.use()`. Parameters can be accessed with `router.param()`. Using `Router` is a nice way to keep things modular in `express`-based server-side code.

### Middleware
Middleware functions in Express have access to the request object `req` and the response object `res`.These functions are used to modify `req` and `res` objects for tasks like parsing request bodies, adding response headers, etc. To restrict it to a specific route and its subroutes, provide that route as the first argument of `app.use()`.

When adding middleware, be sure to take care of the order of your code on the page!

Significant third-party middleware includes the packages `body-parser`, `cookie-parser`, and `express-session`.