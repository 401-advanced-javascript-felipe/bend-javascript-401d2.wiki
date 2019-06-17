[Node.js event emitter explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
* All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.
* By default, all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.
* If we want to break that flow and switch to asynchronous mode then we can use setImmediate() or process.nextTick() methods

[Event-Driven Programming in Node.js](https://alligator.io/nodejs/event-driven-programming/)
*
*
*