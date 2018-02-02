Welcome to the Vertx-ESP8266 wiki!

As I was looking for a small framework to develop loosely coupled services in a microcontroller, I thought about using the ideas of other fun frameworks like node.js. The java framework Vertx is based on the same concept of event handling , which avoids concurrency issues and is based on non-blocking execution.

To handle this way of working the use of C++ lambda's makes things a lot easier and readable.

So the framework supports 2 verticles : FreeRtos task of CoRoutine aka ProtoThread.
