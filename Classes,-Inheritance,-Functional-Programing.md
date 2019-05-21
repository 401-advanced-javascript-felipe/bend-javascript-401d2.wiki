## Top important points
### 3 Different Kinds of Prototypal Inheritance: ES6+ Edition

* When you try to access a property on the new object, it checks the object’s own properties first. If it doesn’t find it there, it checks the `[[Prototype]]`, and so on up the prototype chain until it gets back to `Object.prototype`, which is the root delegate for most objects.
* In JavaScript, any function can create new objects. When it’s not a constructor function, it’s called a factory function
* Functions created for the purpose of extending existing objects are commonly referred to as functional mixins.
* "When would you want to use class inheritance? For me, the answer is simple: “Never.”"
* "Inheritance in JavaScript is so easy, it confuses people who expect it to take effort. To make it harder, we added `class`."