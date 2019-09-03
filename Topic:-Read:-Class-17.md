Read
Node Event Emitters Explained
Event Driven Programming


Read
Node Event Emitters Explained
Event Driven Programming

All objects that emit events are members of EventEmitter class 

These objects expose an eventEmitter.on() function that allows one or more functions to be attached to named events emitted by the object

all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object

An Event Handler is a callback function that will be called when an event is triggered

A Main Loop listens for event triggers and calls the associated event handler for that event

To remove event listeners in EventEmitter we can use the removeListener or removeAllListeners method