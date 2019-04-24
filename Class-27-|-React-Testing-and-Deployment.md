### Static Rendering with `render`
Enzyme's `render` function returns a wrapper similar to other wrappers `mount` and `shallow`; it uses the HTML parsing and traversal library Cheerio behind the scenes. Notice that this API is for rendering of static rather than dynamic components.

### Shallow Rendering with `shallow`
Shallow rendering through Enzyme allows you to test whether a dynamic unit renders, without requiring full rendering on the DOM or rendering of child components. (This is possible with React since React uses a virtual DOM, anyway, so maybe the shallowly-rendered React component object's required child values are just filled in with dummy values for the purpose of testing.) There are a number of methods for testing shallowly rendered components.

### Full Rendering with `mount`
Full DOM rendering is good for when you have many components that interact with each other or the DOM or want to test nested child components.

### Snapshot Testing with Jest
Snapshot tests are useful whenever you want to make sure your UI does not change unexpectedly. Snapshots generate a serializable value for the React tree and then complain if it gets changed. To update a snapshot, run `jest --updateSnapshot`. Snapshots are not generated on CI systems but can be committed, and the CI will expect components to match their snapshots.

### Continuous Deployment with AWS
It is possible to set up pipelines to have your projects automatically deploy to AWS on update using CloudFront, CodeBuild, CodePipelines, and other services. Even though setting up such a pipeline is a hassle, you should probably do it because AWS is terrible and you don't want to have to fool with them any more than you have to.