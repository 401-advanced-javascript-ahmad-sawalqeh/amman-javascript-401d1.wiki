# What is JSON Web Token?
* compact and self-contained way for securely transmitting information between parties as a JSON object
* open standard
* digitally signed; information can be verified and trusted
may also be encrypted

## When to use JWT?
* Authorization
* Information Exchange

## JWT Structure

`xxxxx.yyyyy.zzzzz` (Base64Url encoded)

* Header (typically token type and signing algorithm)
* Payload (registered/public/private claims)
* Signature (Header, Payload, Secret, Algorithm)

## JWT Debugger

[jwt.io Debugger](https://jwt.io/)

## How does JWT work?

* when a user successfully logs in using credentials, a JWT is returned

* when the user wants to access a protected route/resource, the user agent sends the JWT
typically in the Authorization header using the Bearer schema:
`Authorization: Bearer <token>`

* the server's protected routes will check for a valid JWT