# **REDUX MIDDLEWARE & HOOKS**
* **Redux Middleware** - provides a third-party extension point between dispatching an action, and the moment it reaches the reducer
* **hook APIs** - an alternative to the existing connect() Higher Order Component. These APIs allow you to subscribe to the Redux store and dispatch actions, without having to wrap your components in connect().
* **`useSelector()`** - allows you to extract data from the Redux store state, using a selector function.
* **memoizing selectors** - (created via createSelector from reselect) have internal state, and therefore care must be taken when using them
* **`useDispatch()`** - returns a reference to the dispatch function from the Redux store
* **`useStore()`** - returns a reference to the same Redux store that was passed in to the <Provider> component
* **<Provider>** - a component that allows you to specify an alternate context via the context prop
* **stale props** - any case where a selector function relies on this component's props to extract data and/or a parent component would re-render and pass down new props as a result of an action but this component's selector function executes before this component has had a chance to re-render with those new props
* **zombie child** - the case where multiple nested connected components are mounted in a fi.rst pass, causing a child component to subscribe to the store before its parent. Or an action is dispatched that deletes data from the store, such as a todo item, or the parent component would stop rendering that child as a result. However, because the child subscribed first, its subscription runs before the parent stops rendering it. When it reads a value from the store based on props, that data no longer exists, and if the extraction logic is not careful, this may result in an error being thrown.
