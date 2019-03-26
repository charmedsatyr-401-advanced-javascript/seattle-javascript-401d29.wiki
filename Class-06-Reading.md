### HTTP
HTTP stands for Hypertext Transfer Protocol. It's stateless because stable state between clients and servers is not possible to store with the request/response method.

### URLS
URLS (Uniform Resource Locators) start with `http` or `https` and have a default port of `80`. They reveal the identity of the particular host with which we want to communicate, and provide APIs for our web requests (`GET`, `POST`, `PUT`, and `DELETE` being most typical).

### Status Codes
When clients initiate requests to the server, the server responds with status codes and message payloads that correspond to the event or action taken. 2xx codes usually indicate success, 3xx indicate redirection, 4xx indicate client error, and 5xx indicate server error.

### Request and Response Message Formats
Message headers and bodies have specific structures that must be followed. 

### Tooling
Client requests are generally happen through browsers. A number of different tools can help you view HTTP traffic, like Chrome/Webkit inspector. Others can help you build servers, like Node.js's Express.js framework or Ruby on Rails.