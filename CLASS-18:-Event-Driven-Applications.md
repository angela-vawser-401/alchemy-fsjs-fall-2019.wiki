# **Event-Driven Quick Sheet**
* **Event-Driven Programming** - A logical pattern used to confine programming within to avoid issues of complexity and collision. All objects that emit events are members of EventEmitter class.
* **Event Handler** - a callback function that will be called when an event is triggered.
* **Event Listener** - all listeners attached to a particular event object are called by the EventListener object synchronously in the order in which they are registered or attached to the event object.
* **Main Loop** - listens for event triggers and calls the associated event handler for that event.
* **EventEmitter** - defined and exposed by the events module, it allows us to get started incorporating Event-Driven Programming in our project right away.
* **removeListener / removeAllListeners** - method used to remove event listeners in EventEmitter.
* **Object Oriented Programming** - promotes the idea that all behavior of an individual unit (or object) be handled from code within that unit. Using this approach, applications are built with many different units that all speak to and interact with each other.