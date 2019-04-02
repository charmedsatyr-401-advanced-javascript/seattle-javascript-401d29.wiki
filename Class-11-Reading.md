### JSON Web Tokens
JWTs are JSON objects that are signed using a secret or public/private keypair. They are used to authenticate users and to validate requests for access. Since the signature is calculated using both the header and the payload, they can verify the integrity of information exchanged.

JWTs have three parts:
* Header, a Base64URL encoded JSON that includes the JWT token and the signing algorithm used
* Payload, a Base64Url encoded JSON that contains the information sent and the claims (registered, public, or private, which may contain statements about the user) 
* Signature, which is the encoded header, the encoded paylod, a secret, and the algorithm specified in the header, signed by that with a cryptographic key.

The output is three Base64-URL strings separated by dots that can be easily passed in HTML and HTTP environments.

JSON web tokens are typically returned in the Authorization header, using the Bearer schema, when a user successfully logs in using their credentials.

There are many benefits to using JSON Web Tokens over other types of tokens. Just make sure not to put sensitive information in one.


### Authentication
Authentication is the process of verification that an individual, entity, or website is who it claims to be. Usually with web apps, this involves submissing an username/ID/password.

Session management is a process by which a server maintains the state of an entity interacting with it. Sessions should be unique per user and are hard to manage...

Pro tips:
* User IDs should generally be case insensitive and unique, and maybe assigned for better security.
* Don't allow login with sensitive accounts to any front end user interface
* Don't use the same auth internally for unsecured access
* Implement proper password strength controls (length >= 10, proper complexity, etc.)
* Implement secure password recovery
* Store passwords securely
* Transport passwords only over TLS or other strong transport
* Require Re-authentication for Sensitive Features
* Consider Strong Transaction Authentication (both browser and server auth and validation by a third party)
* Authentication and Error Messages should be properly implemented.
* Log authentication functions and monitor for attacks
* There are many other resources to help you improve your security...

### Basic access authentication
In the context of an HTTP transaction, basic access authentication is a method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request. In basic HTTP authentication, a request contains a header field of the form Authorization: Basic <credentials>, where credentials is the base64 encoding of id and password joined by a colon.


### Hashing, salting, and Bcrypt
* Don't store plaintext passwords
* Don't store sha1 hashed passwords
* Don't store sha1 passwords + fixed salt
* Don't store sha1 + per-user-salt + passwords
* Use bcrypt, which executes encryption/hash functions many times in a loop with a per-user salt
* Choose a good password