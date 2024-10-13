## What is JavaScript?

JavaScript is a high-level, interpreted programming language primarily used for web development. It allows developers to add interactivity and dynamic content to websites. JavaScript is supported by all major browsers and can be used both on the client side (in the browser) and server side (with platforms like Node.js). It is a versatile language known for its asynchronous capabilities and event-driven programming model.

## What is Hoisting?

Hoisting is a JavaScript behavior where variable and function declarations are moved to the top of their containing scope during the compilation phase. This means that you can use a variable or function before it's declared in the code, but this will result in `undefined`.

```js
console.log(x); // Output: undefined
var x = 5;

// The above code is interpreted as follows during hoisting:
var x;
console.log(x);
x = 5;
```

In this example, even though `console.log(x)` appears before the variable `x` is declared and assigned a value, it doesn't result in an error. During hoisting, the declaration of `var x` is moved to the top, but the assignment `x = 5`, stays in place. As a result, the output is `undefined`.
When a variable is hoisted, JavaScript automatically assigns it an initial value of `undefined`. It remains `undefined` until it's explicitly initialized.

To avoid hoisting, we can run JavaScript in strict mode by using `"use strict"` on top of the code:

```js
"use strict"
console.log(x); // Error: 'x' is not declared
var x = 5;
```

## What is Closure?

A closure is a function that has access to variables from its outer (enclosing) scope, even after the outer function has finished executing. Closures allow you to create private variables and methods, and they play a crucial role in maintaining state in JavaScript.

```js
var a = 10;

function outerFunction(a) {
	var b = 20;

	function innerFunction() {	
	    console.log(a + b);
	}

	return innerFunction;
}

var closureExample = outerFunction(a);
a = 30;
closureExample(); // Output: 30
```

The code snippet uses a **closure** to keep a reference to the outer scope of `outerFunction()` within the function `innerFunction()`. Even when `outerFunction()` is finished executing and `innerFunction()` is returned, the reference to the outer scope remains, meaning that the value of `a` is still accessible and remains unchanged.

The initial value assigned to `a` is $10$, is passed as an argument when `outerFunction(a)` is invoked. So when we assign the result of `outerFunction()` to `closureExample`, it stores the reference to the scope of `outerFunction()`, where `a` is still set to $10$, regardless of any changes made to `a` outside of the function.

Therefore, when we call `closureExample()`, it will run `innerFunction()`, which logs the value of `a + b`, which is $10+20=30$.

Execution order:
1. **Function Declaration:**
	- `a` is declared and assigned the value `10`.
	- `outerFunction` is declared.
2. **Function Call:**
	- `outerFunction()` is called.
	- `b` is declared and assigned the value `20`.
	- `innerFunction` is declared inside `outerFunction`.
3. **Return:**
	- `innerFunction` is returned from `outerFunction`. At this point, `outerFunction` finishes its execution.
4. **Function Assignment:**
	- `closureExample` is assigned the returned value of `outerFunction`, which is `innerFunction`.
5. **Function Call (Closure):**
	- `closureExample()` is called.
	- `innerFunction` executes and logs the value of `a + b`, which is `30`.

## What is Promises?

Promises are a way to handle asynchronous operations in JavaScript. A promise represents the eventual completion or failure of an asynchronous operation and its resulting value.

```js
function fetchData() {
	return new Promise((resolve, reject) => {
	    // Simulating an asynchronous operation (e.g., fetching data from a server)
	    setTimeout(() => {
			const data = {
				message: 'Data fetched successfully'
			};

		    // Resolve the promise with the data
		    resolve(data);

		    // Reject the promise with an error
		    reject(new Error('Failed to fetch data'));
		}, 2000);
	});
}

// Using the promise using then, catch and finally chaining
fetchData()
	.then((result) => {
		console.log(result.message);
	})
	.catch((error) => {
		console.error(error.message);
	})
	.finally(() => {
		console.log('clean up');
	});

// Using the promise using await
try {
	const result = await fetchData();
	console.log(result.message);
} catch (error) {
	console.error(error.message);
} finally () {
	console.log('clean up');
}
```

- The Promise constructor takes a function with `resolve` and `reject` parameters.
- If the operation is successful, we call `resolve` with the data; otherwise, we call `reject` with an error.
- We use `.then()` to handle the resolved value and `.catch()` to handle any errors.

## What is IIFE?

An IIFE is a JavaScript function that is immediately executed after it is defined. It is a way to create a private scope for variables, preventing them from polluting the global scope. IIFE is often used to encapsulate code and avoid naming conflicts.

```js
(function() {
	// Your code here
	var localVar = 'IIFE Example';
	console.log(localVar);
})(); // Output: IIFE Example
```

The variable `localVar` is only accessible within the IIFE, keeping it separate from the global scope. IIFE is commonly used in scenarios where you want to create a module or isolate a piece of code.

## What is difference between var, let and const?

1. **`var`:**
	- `var` is function-scoped. It is hoisted to the top of its function scope during compilation.
	- It allows redeclaration and reassignment.
	- It doesn't have block scope, which can lead to unexpected behavior.

```js
var x = 10;

if (true) {
	var x = 20;
	console.log(x); // Output: 20
}

console.log(x); // Output: 20
```

2. **`let`:**
	- `let` is block-scoped. It is hoisted to the top of its block scope during compilation.
	- It allows reassignment but not redeclaration within the same scope.

```js
let y = 10;

if (true) {
	let y = 20;
	console.log(y); // Output: 20
}

console.log(y); // Output: 10
```

3. **`const`:**
	- `const` is block-scoped like `let`.
	- It must be initialized during declaration and cannot be reassigned.

```js
const z = 10;
// Uncommenting the line below will result in an error:
// z = 20; // Error: Assignment to constant variable.
```

Choose `const` when the variable won't be reassigned, and use `let` when we need reassignment. Avoid using `var` due to its lack of block scope and potential issues with hoisting.

## What is this keyword?

The `this` keyword in JavaScript refers to the object it belongs to. Its value is determined by how a function is called. In a global context, `this` refers to the global object (e.g., `window` in browsers), while in a method, it refers to the object the method was called on.

```js
// Global context
console.log(this === window); // Output: true

// Inside a function
function showThis() {
	console.log(this);
}

showThis(); // Output: window (in a browser environment)

// Inside an object method
const myObject = {
	property: 'I am an object property',
	showProperty: function() {
	    console.log(this.property);
	}
};

myObject.showProperty(); // Output: I am an object property
```

## What is prototype inheritance?

Prototype inheritance is a mechanism in JavaScript where objects can inherit properties and methods from other objects through a prototype chain. Each object in JavaScript has a prototype object, and if a property or method is not found on the object itself, JavaScript looks up the prototype chain until it finds the property or reaches the end of the chain.

```js
// Parent constructor function
function Animal(name) {
	this.name = name;
}

// Adding a method to the prototype
Animal.prototype.sound = () => {
	console.log('Generic animal sound');
};

// Child constructor function
function Dog(name) {
	// Call the parent constructor
	Animal.call(this, name);
}

// Set up prototype chain
// Dog.prototype.constructor is set to Animal
Dog.prototype = Object.create(Animal.prototype);

// Changing the Dog.prototype.constructor back to Dog
Dog.prototype.constructor = Dog;

// Adding a method to the child prototype
Dog.prototype.bark = () => {
	console.log('Woof!');
};

// Create instances
const genericAnimal = new Animal('Generic Animal');
const myDog = new Dog('Buddy');

// Using inherited methods
genericAnimal.sound(); // Output: Generic animal sound
myDog.sound(); // Output: Generic animal sound

// Using child-specific method
myDog.bark(); // Output: Woof!
```

- The `Animal` function is a constructor for creating animal objects.
- A method (`sound`) is added to the `Animal` prototype.
- The `Dog` function is another constructor that inherits from `Animal`.
- The `Dog` prototype is set to a new object created from the `Animal` prototype, establishing the prototype chain.
- A method (`bark`) is added to the `Dog` prototype.
- Instances of `Animal` and `Dog` can use both inherited (`sound`) and specific (`bark`) methods.

## Difference between == and === ?

Both are comparison operators. The difference between both the operators is that $==$ is used to compare values whereas, $===$ is used to compare both values and types.

```js
var x = 2;
var y = "2";
console.log(x == y); // Output: true
console.log(x === y); // Output: false
```

Value of both `x` and `y` is $2$, but, type of `x` is `number` and type of `y` is `string`.

## What is Higher Order Function?

A higher-order function is a function that takes one or more functions as arguments or returns a function as its result. Higher-order functions are a fundamental concept in functional programming and provide a powerful way to abstract and manipulate behavior.

```js
// Higher-order function
// Function that takes another function as an argument
function operateOnNumbers(a, b, operation) {
	return operation(a, b);
}

// Normal functions
// Functions to be passed as arguments
function add(x, y) {
	return x + y;
}

function multiply(x, y) {
	return x * y;
}

// Using the higher-order function
const resultAddition = operateOnNumbers(5, 3, add);
console.log('Result of addition:', resultAddition); // Output: 8

const resultMultiplication = operateOnNumbers(5, 3, multiply);
console.log('Result of multiplication:', resultMultiplication); // Output: 15
```

## What is call(), apply() and bind()?

1. `call()`: This method invokes a method (function) by specifying the owner object.

```javascript
function sayHello() {
	return "Hello " + this.name;
}

var obj = { name: "Sandy" };
sayHello.call(obj); // Output: Hello Sandy	
```

```javascript
var person = {
	age: 23,
	getAge: function() {
	    return this.age;
	}
}

var person2 = { age: 54 };
person.getAge.call(person2); // Output: 54
```

`call()` accepts arguments.

```javascript
function saySomething(message) {
	return this.name + " is " + message;
}

var person4 = { name: "John" };
saySomething.call(person4, "awesome"); // Output: John is awesome
```

2. `apply()`: The apply method is similar to the `call()` method. The only difference is that, `call()` method takes arguments separately whereas, `apply()` method takes arguments as an array.

```javascript
function saySomething(message) {
	return this.name + " is " + message;
}

var person4 = { name: "John" };
saySomething.apply(person4, ["awesome"]); // Output: John is awesome
```

3. `bind()`: This method returns a new function, where the value of `this` keyword will be bound to the owner object, which is provided as a parameter.

```javascript
var bikeDetails = {
	displayDetails: function(registrationNumber, brandName) {
		return this.name + ", " + "bike details: " + registrationNumber + ", " + brandName;
	}
}

var person1 = { name: "Vivek" };

// Binds the displayDetails function to the person1 object
var detailsOfPerson1 = bikeDetails.displayDetails.bind(person1, "TS0122", "Bullet");
detailsOfPerson1(); // Output: Vivek, bike details: TS0122, Bullet
```

## What is setTimeout, clearTimeout, setInterval, clearInterval?

```js
// Using setTimeout and clearTimeout
function delayedFunction() {
	console.log("This function is delayed by 2000 milliseconds.");
}

const timeoutId = setTimeout(delayedFunction, 2000);

// Cancel the timeout before it executes
clearTimeout(timeoutId);

// Using setInterval and clearInterval
let counter = 0;

function intervalFunction() {
	counter += 1;
	console.log(`Interval ${counter}: Executing every 1000 milliseconds.`);

	if (counter === 5) {
	    clearInterval(intervalId); // Stop the interval after 5 iterations
	    console.log("Interval stopped after 5 iterations.");
	}
}

const intervalId = setInterval(intervalFunction, 1000);

// Cancel the interval before it completes
clearInterval(intervalId);
```

## What is debouncing?

Debouncing is a technique used to ensure that time-consuming tasks do not fire so often, making it more efficient, especially for events like resizing or scrolling.

```js
// Debounce function
function debounce(func, timeout = 500) {
	let timer;

	return (...args) => {
		clearTimeout(timer);

		timer = setTimeout(() => {
			func.apply(this, args);
		}, timeout);
	};
}

function fetchResults() {
	console.log("Fetching input suggestions");
	// Time consuming task
}

const processChange = debounce(() => fetchResults());
```

## What is throttling?

