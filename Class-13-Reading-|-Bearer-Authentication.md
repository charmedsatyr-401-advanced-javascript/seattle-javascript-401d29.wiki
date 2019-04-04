### JSON Web Token
A JWT is a compact claims representation format intended for space-constrained environments such as HTTP Authorization headers and URI query parameters. JWTs encode JSONs as the payload of a JSON Web Signature or JSON Web Encryption structure, enabling the claims to be digitally signed or encrypted.

JWT is pronounced "jot"...

In other words, a JWT is a string that represents the claims of an encoded JSON object. It's generally transmitted as a sequence of URL-safe characters separated by periods, where each part contains a base64URL-encoded value.

These values correspond to a
* Header
* Payload
* Signature

and all together make a sequence like `xxxxx.yyyyy.zzzzz`.

###### Header
The header might look like this:
```
{
  "alg": "HS256",
  "typ": "JWT"
}
```

But base64URL encoded. The parameters might be `typ`, `cty`, `alg`...


###### Payload
The JWT Claims Set is a jSON object that contains the claims of the JWT. The claim is a piece of information about a subject and is represented by a name/value pair of string/JSON. JWT might be nested.

JWT Claims might have a structure like the following:
```
     {"iss":"joe",
      "exp":1300819380,
      "http://example.com/is_root":true}
```

or like this:

```
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true
}
```
but Base64Url encoded. Sometimes the JWT Payload could correspond to a UTF-8 representation of this, converted to Base64url encoding.

Claims might include the following:
* "iss" (Issuer) Claim
* "sub" (Subject) Claim
* "aud" (Audience) Claim
* "exp" (Expiration Time) Claim
* "nbf" (Not Before) Claim
* "iat" (Issued At) Claim
* "jti" (JWT ID) Claim

###### Signature
The signature is obtained by cryptographically signing the encoded header and the encoded payload. NOT the plaintext header and payload--you want to be able to verify header and payload are valid before you re-encode them.

### How do JWT Work?
###### To create a JWT:
1. Create a JWT Claims Set containing the desired claims.
1. Let the Message be the octets of the UTF-8 representation of the JWT Claims Set.
1. Create a JOSE Header containing the desired set of Header Parameters. The header MUST conform to either the JWS or JWE specification.
1. Let the message be the JWS or JWE if the nested signing or encryption will be performed, and return to Step 3, using a `cty` (content type) value of "JWT" in the new JOSE Header created in that step.
1. Otherwise, let the resulting JWT be the JWS or JWE.

###### Authentication process
When a user wants to access a protected route or resource, the user agent should send the JWT, typically in the Authorization header using the Bearer schema:

`Authorization: Bearer <token>`

The server's protected routes will check for a valid JWT in the `Authorization` header, and if it's present, the user will be allowed to access protected resources, and the data in the JWT might reduce the need to query the database for certain resources.

The above method avoids the use of cookies and therefore CORS won't be an issue.

Steps:
1. Login request
1. Generate a JWT and send it back
1. The JWT is stored in the user's localStorage
1. The JWT is sent with a user's new request back to the server
1. The JWT is verified, and authorized content is returned.

### There are many steps to validate JWT...