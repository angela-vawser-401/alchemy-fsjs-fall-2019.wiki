# **HOOKS**
_Hooks are functions that let you “hook into” React state and lifecycle features from function components — they let you use React without classes._
* **useState _(replaces setState)_** - returns a pair: the current state value and a function that lets you update it.
* **useEffect _(replaces componentDidMount | componentDidUpdate | componentWillUnmount)_** - adds the ability to perform side effects from a function component.
## **LESS POPULAR BUILT-IN HOOKS**
* **useContext** - lets you subscribe to React context without introducing nesting.
* **useReducer** - lets you manage local state of complex components with a reducer.
## **HOOK RULES**
1. Only call Hooks at the top level. Don’t call Hooks inside loops, conditions, or nested functions.
2. Only call Hooks from React function components. Don’t call Hooks from regular JavaScript functions. (There is just one other valid place to call Hooks — your own custom Hooks. We’ll learn about them in a moment.)
## **CUSTOM HOOKS**
_Custom Hooks allow you to reuse some stateful logic between components without adding more components to your tree. If a function’s name starts with ”use” and it calls other Hooks, we say it is a custom Hook._