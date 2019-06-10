[Basic access authentication](https://en.wikipedia.org/wiki/Basic_access_authentication)
* HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages; rather, HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes.

* The Authorization field is constructed as follows:
1 The username and password are combined with a single colon (:). This means that the username itself cannot contain a colon.
2 The resulting string is encoded into an octet sequence. The character set to use for this encoding is by default unspecified, as long as it is compatible with US-ASCII, but the server may suggest use of UTF-8 by sending the charset parameter.
3 The resulting string is encoded using a variant of Base64.
4 The authorization method and a space (e.g. "Basic ") is then prepended to the encoded string.

[Introduction to JSON Web Tokens](https://jwt.io/introduction/)
* When should you use JSON Web Tokens: 
  * Authorization and
  * Information Exchange

* In its compact form, JSON Web Tokens consist of three parts separated by dots (.), which are:
  * Header
  * Payload
  * Signature
Therefore, a JWT typically looks like the following.
xxxxx.yyyyy.zzzzz

[Authentication Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authentication_Cheat_Sheet.md)
Authentication Responses
An application should respond with a generic error message regardless of whether the user ID or password was incorrect. It should also give no indication to the status of an existing account.

Incorrect Response Examples
"Login for User foo: invalid password"
"Login failed, invalid user ID"
"Login failed; account disabled"
"Login failed; this user is not active"
Correct Response Example
"Login failed; Invalid userID or password"