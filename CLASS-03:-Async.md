# **Async Quick Guide**
* **Asynchronous Function** - A function which operates asynchronously via the event loop, using an implicit _Promise_ to return its result. The **async function** defines an asynchronous function, which returns an _AsyncFunction_ object.
* **Promise** - object that represents the eventual completion (or failure) of an asynchronous operation, and its resulting value.
* **Parameters:** name, param, statements | **Return Value:** Promise
## Async Function Expressions
* **Await** - Simplifies the behavior of using promises synchronously and performs some behavior on a group of Promises.
* **sequentialStart** - Execution suspends 2 seconds for the first await, and then again another 1 second for the second await.
* **concurrentStart** - Both timers are created and then awaited.
