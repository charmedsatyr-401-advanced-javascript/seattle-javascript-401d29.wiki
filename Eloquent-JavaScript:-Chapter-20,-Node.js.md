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