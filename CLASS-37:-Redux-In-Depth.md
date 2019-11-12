# **REDUX IN-DEPTH**
## **3 Principles of State**
1. **Single source of truth:** The state of your whole application is stored in an object tree within a single store.
1. **State is read-only:** The only way to change the state is to emit an action, an object describing what happened.
1. **Changes are made with pure functions:** To specify how the state tree is transformed by actions, you write pure reducers.
## **What are Actions?**
1. Actions are payloads of information that send data from your application to your store. 
1. Actions are the only source of information for the store. 
1. Actions are sent to the store using `store.dispatch()`.
1. Actions are plain JavaScript objects. 
1. Actions must have a `type` property that indicates the type of action being performed. Types should typically be defined as string constants.
1. _Action Creators_ are functions that create actions.
## **What are Reducers?**
1. The reducer is a pure function that takes the previous state and an action, and returns the next state.
1. The reducer must be pure. Given the same arguments, it should calculate the next state and return it.
1. `combineReducers()` generate a function that calls your reducers with the slices of state selected according to their keys, and combines their results into a single object again.