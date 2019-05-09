### Hooks
Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class. 

Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes.

#### Hooks include:
* Effect hook - `useEffect` adds the ability to perform side effects from a function component.
* State hook - `useState` - You can call this function from an event handler or somewhere else in a function component. It’s similar to `this.setState` in a class, except it doesn’t merge the old and new state together.
* Custom hooks!

#### Rules
* Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions.