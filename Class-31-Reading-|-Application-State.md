### Redux Store
1. A single source of truth: The state of your whole application is stored in an object tree within a single Redux store.
1. The only way to change the state is to emit an action.
1. Pure reducers specify how the state tree is transformed.

### Testing
Enzyme and Jest, with `redux-mock-store`, can help you mock the right setup in your Redux application state tests.

Redux reducers and actions are pretty easy to test because they're pure functions.