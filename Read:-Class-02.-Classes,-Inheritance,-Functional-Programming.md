# Functional Programming

Functional programming means programming with a distinction between pure code and impure code. **Pure code** has no side effects. It’s referentially transparent. **Impure code** contains (and often relies on) side effects, so running it twice is different from running it once.

Functional programming is about modeling your solution as pure functions. **Pure functions** return a value solely based on what was passed into it.

>  “impure” function:(relies on external state, produces a “side effect”)

```
var tax = .075;
function calculateMealPrice( mealTotal ) {
  let mealTax = (mealTotal * tax);
  mealTotal += mealTax;
  console.log('Tax Charged:', mealTax);
  return mealTotal;
}
let total = calculateMealPrice( 150 )
console.log(total)
```
> “pure” function: (no side effects, esoteric state, consistent results)

```
function multiply(x,y) {
  return x * y
}
console.log(multiply(3,5));
```

A **higher order** function is simply a function that operates on other functions. They can take in a function as input, or return one as output.
e.g: Squaring numbers in an array without a Higher-order function:
```
const arr1 = [1, 2, 3];
const arr2 = [];
for(let i = 0; i < arr1.length; i++) {
  arr2.push(arr1[i] * arr1[i]);
}
console.log(arr2); // [1,4,9]
```
and with the Higher-order function map:
```
const arr1 = [1, 2, 3];
const arr2 = arr1.map(function(item) {
  return item * item;
});
console.log(arr2); // [1,4,9]
```
The main tenets of functional programming:
* Pure Functions
* Higher Order Functions, Examples: map, filter, reduce
* Immutable State

# Objects and Inheritance

when methods or properties are attached to object’s prototype they become available for use on that object and its descendants. When you use class and extends keywords internally JavaScript will still use prototype-based inheritance.

> Prototypal Inheritance

```
function Animal(name) {
  this.name = name;
}
Animal.prototype.walk = function() {}

function Bird(name) {
  // I can do all the things animals can do!
  Animal.call(this, name);
}
// Unlike other animals, birds can fly
Bird.prototype.fly = function() {}
```

> The same thing with classes (much cleaner!)

* `function()` becomes `class {}`
* `call()` becomes `extends`
```
class Animal {
  constructor(name) {
    this.name  = name;
  }

  walk() {}
}

// Thanks to 'extends', all birds can now do all things animals can
class Bird extends Animal {
  // Birds can also do their own thing.
  fly() {}
}
```

# Errors

Error messages are super important tools for debugging broken code. Javascript has many built in error messages, Writing good error messages is critical for finding and fixing bugs in deployed applications.

### Writing Good Error Messages
A great error message should have the following features

* a timestamp so that a timeline of the error can be made
* a message about the problem that occurred
* a message about the cause of the problem
* a consistent format (so that it can be parsed and searched)
* a severity level (low, med high) or (0 - 10)
```
// creating a smart error
class Bug extends Error {
  constructor({problem, cause, level=0, timestamp=new Date().toISOString()}){
    super(`__ERROR__ ${problem}: ${cause} (LEVEL ${level}) (TIMESTAMP ${timestamp})`)
    this.problem = problem
    this.cause = cause
    this.level = level
    this.timestamp = timestamp
  }
}

let error = new Bug({problem: 'cannot create user', cause: 'requires password'})
```

# Handling Thrown Errors

 Javascript has a `try {}` catch (error) {}` syntax for handling this.
```
let userInput = '{'
try {
 let data = JSON.parse(userInput)
 // do something with data
} catch(e) {
  console.error(e)
}
```

### System Error Cheat Sheet
* `EACCESS` - an attempt to access a file without the right permissions
* `EADDRINUSE` - an attempt to start a server on a PORT that is already in use
* `ECONNREFUSED` - a connection was deliberately refused by the target machine
* `ECONNRESET` - a connection was forcibly closed by a peer
* `EEXIST` - a file exists and the attempted action required that it didn’t
* `EISDIR` - an action expected to act on a file but found a directory
* `EMFILE` - too many files were open for your operating system to handle
* `ENOENT` - an action expected a file, but did not find one
* `ENOTDIR` - an action expected a directory, but found something else
* `ENOTEMPTY` - an action expected an empty directory, but found one with data in it
* `EPERM` - an attempt to do something that you currently don’t have permissions to do
* `EPIPE` - an attempt to write data to a connection that had been closed