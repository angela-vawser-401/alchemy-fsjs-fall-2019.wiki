# **Rendering Elements Quick Guide**
### **Render an Element to the DOM**
* Applications built with React usually have a single root DOM node
* Render a React element to a root DOM node by passing both to ReactDOM.render()
### **Update the Rendered Element**
* React elements are immutable
* Update the UI by creating a new element and passing it to ReactDOM.render()
### **React Only Updates What’s Necessary**
* React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state