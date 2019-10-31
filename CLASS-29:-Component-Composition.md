# **props.children Quick Guide**
_**props.children is used to display whatever you include between the opening and closing tags when invoking a component.**_
* React.Children - provides utilities for dealing with the this.props.children opaque data structure.
* React.Children.map - invokes a function on every immediate child contained within children. If children is an array it will be traversed and the function will be called for each child in the array. If children is null or undefined, this method will return null or undefined rather than an array.
* React.Children.forEach - like React.Children.map() but does not return an array.
* React.Children.count - Returns the total number of components in children, equal to the number of times that a callback passed to map or forEach would be invoked.
* React.Children.only - verifies that children has only one child (a React element) and returns it.
* React.Children.toArray - returns the children opaque data structure as a flat array with keys assigned to each child.
* React.Fragment - lets you return multiple elements in a render() method without creating an additional DOM element
* React.createRef - creates a ref that can be attached to React elements via the ref attribute.
* React.forwardRef - creates a React component that forwards the ref attribute it receives to another component below in the tree.
* React.lazy() - lets you define a component that is loaded dynamically.
* React.Suspense - lets you specify the loading indicator in case some components in the tree below it are not yet ready to render. 
