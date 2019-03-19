JavaScript is getting a lot of attention! Here are some important topics in ES6:

### Arrow functions
Arrow functions are shorter syntax that will replace anonymous functions.

### let keyword; block scopes
`let` is the new keyword for declaring variables with block scope, which helps you avoid global variables.

### Classes and inheritance
JavaScript isn't exactly an object-oriented language, but it includes OO keywords and concepts like `class` and inheritance. However, there are no keywords for private methods or properties.

The newer syntax is less verbose than the old one.

### Default parameters
Default parameters allow you to set a default value for an argument in a function if none is provided.

### Destructured assignment
Allows objects and arrays can be declared more simply.

### Generators
Generators are types of iterators and use `function*` and `yield` together to allow custom iterators implementations.

### Iterators
`for...of` can be used with built-in iterables: String, Array, TypedArray, Map, and Set.

### Maps
Maps substitute objects to store key/value pairs. Pairs are stored as 2-element arrays `[key, value]`. Map methods include:
```
map.has(key)  // boolean
map.set(key, value)
map.get(key) // value
map.delete(key)
```

### Promises
ES6 supports promises.

### Rest parameters
Rest parameters remove the need for dealing with the `arguments` object.

### Sets
Sets are a useful data-type for scenarios where we have to avoid repetitions and use heterogeneous data-types elements (String, Array, Number, etc.).
Some common methods are:
```
set.size       returns its size
set.entries()  returns entries in insertion order [v]
set.keys()     returns just values in insertion order [v]
set.values()   returns just values in insertion order [v]
```
In order to manipulate its content
```
set.has(value)  // boolean
set.add(value)
set.delete(value)
```

### Spread operator
Converts an array into a list of parameters.

### Template Literals
Inject values in a string using a template literal!