The main components of this framework are the `Client` and `Server` classes.
Both include just a handful of abstract methods, the implementation of which is left to the protocol-specific subclasses that inherit from them.

The most important ones are the following:
* `public Response handleRequest(Request request);` - procude the response for any request (inside the `Server` class)
* `public Response getResponse(Request request);` - receive the response for the provided request (inside the `Client` class)

# The `Server` class
This is the most important component of the whole project: anything that receives messages and answers to them is considered as a `Server` instance, and should inherit from this class.

The existence of this abstract interface is motivated by one of the most powerful features of the Java language itself: **type inheritance**.
This feature allows for common behaviour to be defined once, and specified only when (and if) needed.

For this reason, the `Server` class itself doesn't know what it's going to happen, when a request is sent: this is an implementation detail that requires a lot to be established, such as the underlying communication protocol or the format of the message exchange between the client and the server.

## APIs
The `Server` class exposes 4 fundamental methods, which should be implemented in the final class run by the physical server:
* `public abstract void start();` - entry point of the server
  * This is the equivalent of the `main()` method of a runnable class: the thread running a `Server` instance should invoke this method
  * Inside the `start()` method, the server instance should run a loop of request acceptance and client handling