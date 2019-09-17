# Prototypal Inheritance: Quick Guide
### Differential Inheritance
**Differential Inheritance** is a common prototype-oriented model that uses the concept that most objects are derived from other, more generic objects, and only differ in a few small aspects.
### Concatenative Inheritance / Cloning / Mixins
**Concatenative inheritance** is the process of copying the properties from one object to another, without retaining a reference between the two objects.
### Functional Inheritance
**Functional inheritance** makes use of a factory function, and then tacks on new properties using concatenative inheritance.
### Composition
**Composition** is a "has-a" relationship whereas Inheritance is an "is-a" relationship. Composition is preferable over Class Inheritance because it is simpler, more expressive, and more flexible. 
## Composable Factory Functions List:
**Stamp** A stamp is a composable factory function that returns object instances based on its descriptor. Stamps have a method called _`.compose()`:_ which when called creates new stamp using the current stamp as a base, composed with a list of composables passed as arguments.
A **composable** is a stamp or a POJO (Plain Old JavaScript Object) stamp descriptor.
A **Descriptor** (or composable descriptor) is a meta data object which contains the information necessary to create an object instance. A descriptor contains:
* `methods` — A set of methods that will be added to the object’s delegate prototype.
* `properties` — A set of properties that will be added to new object instances by assignment.
* `initializers` — An array of functions that will run in sequence. Stamp details and arguments get passed to initializers.
* `staticProperties` — A set of static properties that will be copied by assignment to the stamp.