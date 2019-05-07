### Context
Context provides a way to pass data through the component tree without having to pass props down manually at every level.

* You should use it sparingly because it is a little cumbersome.
* It might be better to rethink your component composition if you think you need it.

### Creating a context
Create a context object with `const MyContext = React.createContext(someDefaultValue)`

### Providing context
Call your context's provider method to create a component whose children will have access to the context `value` prop. The propagation from Provider to children is not subject to the `shouldComponentUpdate` method.

```
<MyContext.Provider value={'boop!'}>
  <Thing>I can use boop!</Thing>
 </MyContext.Provider>
```

### Accessing context
Class components that are children of a Provider can access context with `this.context` in various lifecycle hooks.

A function component that is a React context consumer can be explicitly created with:
```
<MyContext.Consumer>
  {value => /* render something based on the context value */}
</MyContext.Consumer>
```
Note that the child must be a function.

### Multiple contexts
It is possible but not recommended for a component to consume multiple contexts. Use Redux!