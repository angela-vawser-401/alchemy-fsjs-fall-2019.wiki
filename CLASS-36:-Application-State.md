# **REDUX QUICKSHEET**
### _**Redux is a predictable state container for JavaScript apps**_
* helps you write applications that behave consistently
* takes away some of the hassles faced with state management in large applications
* makes sure that the testability of your app isn’t sacrificed
## **Why Redux?**
* Offers great developer experience
* Handles state management in larger apps w/ lots of moving pieces without performance concerns or trading off testability
* Offers great features like logging, hot reloading, time travel, universal apps, record and replay — all without doing so much on your end as the developer
## **3 Redux Principles**
1. One application **STATE OBJECT** in one **STORE**
2. The only way to change the state is to emit an action, an object describing what happened
3. To specify how the state tree is transformed by actions, you write pure reducers
Redux store keeps the application state object.
## **Redux Vocabulary**
* **`store`** - keeps the application state object and is responsible for managing the App’s STATE
* **REDUCER** - a reducing function that takes in two parameters, the STATE of the app, and the ACTION
* **`reducer`** - is the only mandatory argument passed into `createStore()` and always returns the new state of your application
* **`createStore()`** - factory function from Redux that is used to create a Redux STORE
* **`initialState`** - the second argument passed into the `createStore` function call, will always be returned as the state of the application unless the state is updated by performing an action
* **`getState()`** - method on the created store that will return the current state of your application
