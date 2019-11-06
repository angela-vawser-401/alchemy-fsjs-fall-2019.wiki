# **CUSTOM HOOKS QUICKIE**
_**A custom Hook is a JavaScript function whose name starts with ”use” and that may call other Hooks**_
* Custom Hooks are a convention that naturally follows from the design of Hooks, rather than a React feature.
* Custom Hooks are a mechanism to reuse stateful logic, but every time you use a custom Hook, all state and effects inside of it are fully isolated.
* Each call to a Hook gets isolated state.
* Custom Hooks offer the flexibility of sharing logic that wasn’t possible in React components before. You can write custom Hooks that cover a wide range of use cases like form handling, animation, declarative subscriptions, timers, and many more.
## **2 RULES OF HOOKS**
1. Only Call Hooks at the Top Level
1. Only Call Hooks from React Functions