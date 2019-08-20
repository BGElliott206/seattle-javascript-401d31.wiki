
# Inheritance & ES6

In order to claim fluency in JavaScript, it’s important to understand how JavaScript’s native inheritance capabilities work. This is an often neglected area of JavaScript writing and learning, but understanding it can be dramatically empowering.

A **delegate prototype** is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype.

When you try to access a property on the new object, it checks the object’s own properties first. If it doesn’t find it there, it checks the `[[Prototype]]`, and so on up the prototype chain until it gets back to `Object.prototype`, which is the root delegate for most objects.

**Method delegation** can preserve memory resources because you only need one copy of each method to be shared by all instances.

**Factory Functions** are used if a constructor function is not.  This can be used by adding _`Object.create()`_. You can avoid property delegation by setting the prototype to `null` using `Object.create(null)`.

**Concatenative inheritance** is the process of copying the properties from one object to another, without retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.

**Functional inheritance** makes use of a factory function, and then tacks on new properties using concatenative inheritance.  

**Privileged methods** are any methods defined within the closure’s function scope, which gives them access to the private data.

**Stamps** are a composable factory function that returns object instances based on its descriptor. They have a method called _`.compose()`_.  When called the `.compose()` method creates new stamp using the current stamp as a base, composed with a list of _composables_ passed as arguments.

**Composables** are a stamp or a POJO (Plain Old JavaScript Object) stamp _descriptor_.

The `.compose()` method doubles as the stamp’s descriptor.

