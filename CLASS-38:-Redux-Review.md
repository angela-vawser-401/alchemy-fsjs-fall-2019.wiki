# **REDUX REVIEW**
## **QUICK VOCAB LIST:**
* **Object.assign()** - creates copies of objects with new or updated values
* **Spread Operator** - (...) operator to copy enumerable properties from one object to another in a more succinct way
* **Action** - a plain object describing _what happened_
* **Store** - passes two arguments to the reducer: the current state tree and the action. It also saves the complete state tree returned by the root reducer
* **Root Reducer** - may combine the output of multiple reducers into a single state tree
## **COMBINE REDUCERS**
* **`combineReducers()`** turns an object whose values are different reducing functions into a single reducing function you can pass to `createStore()`.
* The state produced by `combineReducers()` namespaces the states of each reducer under their keys as passed to `combineReducers()`
* Takes reducers (object) - an object whose values correspond to different reducing functions that need to be combined into one
* Returns a reducer (function) - invokes every reducer inside the reducers object, and constructs a state object with the same shape