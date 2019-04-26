### The Component Lifecycle
React class components have lifecycle hooks that are called at different stages of the rendering process: during mounting, updating, and unmounting. It's important manipulate your data as needed within the right hook to ensure your data renders as expected.

### Higher-Order Components
Higher-order components take and return components, like higher-order functions take and return functions.

### React Context
Context is just a global state for components. It keeps you from having to pass the same `props` through many layers of components.

### `props.children`
The children are whatever are between the opening and closing tags of your component when you're invoking it. Expecting to render children will help keep your components reusable.

### Composition
React recommends using composition  rather than inheritance to reuse code. That is: a component should expect reusable things like `props.children`, not specifically-named `props` you pass through. Some components should be generalists (`Dialogue`) while others render them in special ways (`WelcomeDialogue`).

*This is very, very important! Otherwise, you will end up with a lot of cool code that you can't use outside of its original project.*