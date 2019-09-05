# Node.js core API

Based on asynchronous event-driven architecture in which certain kind of objects called emitters periodically emit events that cause listener objects to be called.

All objects that emit events are members of EventEmitter class. These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object.

When the EventEmitter object emits an event, all of the functions attached to that specific event are called synchronously. All values returned by the called listeners are ignored and will be discarded.

Example:

`_const EventEmitter = require('events');_

_class MyEmitter extends EventEmitter {}_

_const myEmitter = new MyEmitter();_

_myEmitter.on('event', function(a, b) {_

  _console.log(a, b, this);_

  _// Prints:_

  _//   Technoetics Club MyEmitter {_

  _//     domain: null,_

  _//     _events: { event: [Function] },_

  _//     _eventsCount: 1,_

  _//     _maxListeners: undefined }_

_});_

_myEmitter.emit('event','Technoetics', 'Club');_`

Here we create a myEmitter object and emit event at the end which triggers the callback function and we are able to get the desired output.
By default, all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.