# Basic access authentication

A method for an HTTP user agent (e.g. a web browser) to provide a user name and password when making a request.

## Features

HTTP Basic authentication (BA) implementation is the simplest technique for enforcing access controls to web resources because it does not require cookies, session identifiers, or login pages; rather, HTTP Basic authentication uses standard fields in the HTTP header, removing the need for handshakes.

## Protocol

### Server side

When the server wants the user agent to authenticate itself towards the server, the server must respond appropriately to unauthenticated requests.

### Client Side

When the user agent wants to send authentication credentials to the server, it may use the Authorization field.