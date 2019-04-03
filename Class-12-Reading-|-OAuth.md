### OAuth 2
OAuth requires four roles:
* Client (The 3rd-party app trying to get access to a user's account)
* Resource Server (API server used to access the user's info)
* Authorization Server (The server that presents the interface where the user approves/denied the request (may be same as Resource Server)
* Resource Owner (The user giving access to some portion of their account)

When you make an app, the `Redirect UI` is where users will be redirected. It should be secure.
Client IDs are public, but Secrets should be confidential. It shouldn't be issued if it can't be hidden on a server.

#### Steps: 
1. Display an interface to the Resource Owner
1. Resource Owner clicks and is redirected to Authorization Server
1. Authorization Server redirects Resource Owner back to Client w/auth code
1. Client exchanges the auth code (+client secret and other info) for an access token with the (an) Authorization Server
1. Client can now access the Resource Server

SPAs and Mobile Apps cannot maintain the confidentiality of a client secret and must use a different OAuth flow.


### Building a Simple REST API with Node and OAuth
There are some [really slick things](https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node) you can do!