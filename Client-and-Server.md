# Primary components - `Client` and `Server`

The main components of this framework are the `Client` and `Server` classes.
Both include just a handful of abstract methods, the implementation of which is left to the protocol-specific subclasses that inherit from them.
The most important ones are the following:
* `public Response handleRequest(Request request);` - procude the response for any request (inside the `Server` class)
* `public Response getResponse(Request request);` - receive the response for the provided request (inside the `Client` class)