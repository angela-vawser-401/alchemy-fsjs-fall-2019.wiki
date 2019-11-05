# **React Router Quick Guide**
## **NPM Packages**
* **react-router** - the core routing components and functions for React Router applications
* **react-router-dom & react-router-native** - environment specific (browser and React Native) components that also re-export all of react-router's exports
### **Vocabulary**
* **BrowserRouter** - used when you have a server that will handle dynamic requests
* **HashRouter** - used for static websites
* **History Object** - each router creates a history object, which it uses to keep track of the current location and re-render the website whenever that changes
* **Components** - separating routes and navigation makes it easier to show how React Router works (ie. App, Header, Footer...)
* **Route Component** - the main building block of React Router. Used anywhere that you want to only render content based on the location’s pathname
* **path prop** - a string that describes the pathname that the route matches
* **path-to-regexp** - package to determine if a route element’s path prop matches the current location
* **Switch Component** - used to group <Route>s by iterating over its children elements (the routes) and only rendering the first one that matches the current pathname
* **exact prop** - used to state that the route should only match when the pathname matches the route’s path exactly
* **Link Component** - method of navigation between pages, the URL will be updated and the rendered content will change without reloading the page
### **Route Props**
* **component** — A React component. When a route with a component prop matches, the route will return a new element whose type is the provided React component (created using React.createElement).
* **render** — A function that returns a React element 5. It will be called when the path matches which is useful for inline rendering and passing extra props to the element.
* **children** — A function that returns a React element. It will always be rendered, regardless of whether the route’s path matches the current location.
