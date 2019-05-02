### Async in Redux
When you call an asynchronous API, the moment you start the call and the moment you receive the answer are distinct. In each case, you might require a change in the application state.

However, normal actions are processed by reducers synchronously. To get around this in your app, you might use either different action `type`s or include statuses in your actions for the various states of fetching data. Actions themselves must be dispatched only when they're wanted. Your action creator cannot be asynchronous. Thunk middleware can help you pretend you are dispatching actions asynchronously.

### React Suspense
While you are waiting for your fancy asynchronous action to achieve something, why not show a loader? You can hand Suspense's `createFetcher` a function that returns a Promise and sit back with a cool drink. That function can be used in a `render` function to display the results.