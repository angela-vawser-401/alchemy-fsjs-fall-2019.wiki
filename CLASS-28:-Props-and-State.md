# **Functional vs Class Components**
_React Component - A function which accepts props and returns a React element._
### **SYNTAX:**
* Functional - A plain JavaScript function that accepts props as an argument and returns a React element.
* Class - Requires you to extend from React.Component and create a render function that returns a React element.
### **STATE:**
* Functional - Formerly stateless, you can now use the useState hook to use state in your functional components. 
* Class - use the setState() in your component.
### **LIFECYCLE HOOKS:**
* Functional - Use the useEffect hook to use lifecycle events in your functional components.
* Class - All lifecycle hooks are coming from the React.Component which you extend from in-class components.
### **WHY FUNCTIONAL?**
Easier to Read and Test | Less Code | Best Practices | Performance