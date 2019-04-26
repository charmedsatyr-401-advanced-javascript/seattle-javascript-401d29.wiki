# A GENTLE INTRODUCTION TO JAVASCRIPT TEST DRIVEN DEVELOPMENT: PART 1
### Three reasons to use TDD:
1. It forces one to think, or describe what she wants to do in detail and how to structure the code.
2. It makes debugging easier.
3. It makes coding more fun.

### What is TDD?
1. Red - write a failing test
2. Green - write simple code to make the test pass
3. Refactor - optimize the code

Rinse and repeat.

### Example
The author goes through a TDD/BDD example using Node.js and Mocha. And a cat.

# About Node.js
* Node is an asynchronous, event-driven, JavaScript runtime. It can build scalable network applications that accept many connections concurrently.

* Thread-based networking, which is more common, is relatively inefficient and difficult to use by comparison.

* Node was influenced by Ruby's Event Machine and Python's Twisted but goes further. It presents an event loop as a runtime construct instead of a library, which eliminates the need for a blocking call. Node exits the event loop when there are no more callbacks to perform, as in browser-based JavaScript.

* This means Node is well-suited to foundational integration into web applications.

# Eloquent JavaScript: Chapter 20, Node.js
### Background
Node allows you to apply your JS skills outside of the browser. It is very versatile and makes asynchonous programming easy and convenient.

### The Node Command
You can run the JS in the file 'script.js' with the syntax `node script.js`.

If you run node without a file, it will give you a prompt, which runs in your console and can be exited with `exit`.

There are additional commands available as well. All the standard global JS bindings are present in Node's environment.

### Modules
The CommonJS module system, which uses `require`, is built into Node and allows you to import anything from downloaded packages or external files.

Pathnames for local files should begin with `'./'`, while third-party packages in the `node_modules` folder can be imported without.

Arguments that should be added on the command line can be specified in a file with `process.argv[2]`.

### Installing with NPM
NPM includes lots of JavaScript modules. It is mainly used for downloading packages, using `npm install [package]`.

These packages download to a `node_modules` folder in your project's root directory.

### Package Files
The `package.json` file can be generated using `npm init` and contains project metadata and any dependencies, including those installed using `npm install [package]`.

### Versions
NPM demands that its packages follow semantic versioning, which encodes information about which versions are compatible. This versioning includes three numbers separated by periods, e.g., 2.3.0.

A caret character (^) in front of the version number indicates that any version compatible with the given number may be installed.

`npm` is also used to publish new packages or new versions of packages. Each package must have a unique name.

`yarn` is an `npm` alternative.

### The File System Module
The `fs` module is built in and stands for "file system". It exports functions for working with files and directories.

Examples of such functions are  and `readFile` and `writeFile`. These files take a callback function as last parameter.

Promises are integrated into `fs` but are still a work in progress.

Many `fs` functions have a synchronous variant appended with `Sync`, as in `readFileSync`.

### The HTTP Module
`http` provides functionality for running HTTP servers and making HTTP requests.

### Streams
Writable streams have a `write` method that can be passed a string or a `Buffer` object to write something to the stream.

Readable streams are more complicated. They have "data" and "end" events, so reading from a stream requires event handlers rather than methods. Streams are able to write to standard output.

### A File Server
It is possible to write a local file server using Node.

# getting started with nodeJS on travisCI
Your `.travis.yml` controls a number of important configuration options for your specific JavaScript/Node.js environment.

Think about how you can use it to specify configuration for your
* Node.js version
* default build script
* dependency management
* Gulp file
* yarn version
* Meteor apps
* Meteor packages
* compiler requirements
* ...and much, much more!

# JavaScript   Just another introduction to ES6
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