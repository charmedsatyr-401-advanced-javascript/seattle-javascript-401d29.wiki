### `setState`
`setState` is the only legitimate way to update state after the initial state setup. No other way kicks off reconciliation, which updates the DOM and makes important internal changes to the component based on its change in state. `setState` actually causes React to create a new tree of component elements, which it then renders as necessary.

`setState` takes a function as a second argument or even as a first argument (an 'updater') to help it handle state updates synchronously.

### Functional vs. Class Components
A functional component looks like a JavaScript function that takes a `props` argument. It is probably a dumb presentational component. Functional components transpile fairly well to ES5-.

A class component extends `React.Component`, which has a number of useful lifecycle hooks, and may have state. It is more likely to contain logic for manipulating that state. Class components may pass their state to functional components or to other class components. Class components look a little ugly when they transpile to ES5-.

### React Events
React events (e.g., `onClick`) use camelCase rather than lowercase. You need to make sure your handlers are bound to the right scope, maybe by using an error function, using `.bind(this)` in the constructor, or passing an extra argument to your event handler.

### Forms
HTML5 form elements naturally keep some internal state, so they work a little different in React, which generally likes to keep state in class component constructors. The merge works when inline forms are only given values that are controlled by their components.