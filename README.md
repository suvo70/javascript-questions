# javascript-questions
Yes. Based on our previous discussion, I would prepare you for a **4+ year React developer moving toward Node/Express/MongoDB**, with an interviewer who has **14 years of experience and architect-level exposure**.

For that interviewer, JavaScript questions will likely go beyond "what does `map()` do?" They may ask **why**, **what happens internally**, **edge cases**, and then give you code and ask you to predict the output.

Below is the JavaScript question set I would use.

# JavaScript Interview Questions — 4+ Years + Deep Level

## Quick Navigation

- [2. Hoisting — Deep](#hoisting-deep)
- [3. Closures ⭐⭐⭐](#closures)
- [4. Event Loop ⭐⭐⭐](#event-loop)
- [5. `this` ⭐⭐⭐](#this-keyword)
- [6. Prototypes & Inheritance ⭐⭐⭐](#prototypes-inheritance)
- [7. Objects & References ⭐⭐⭐](#objects-references)
- [8. Array Methods ⭐⭐⭐](#array-methods)
- [9. Reduce — Deep](#reduce-deep)
- [10. Functions — Deep](#functions-deep)
- [12. Destructuring](#destructuring)
- [13. Equality ⭐](#equality)
- [14. Promise ⭐⭐⭐](#promise)
- [15. Async/Await ⭐⭐⭐](#async-await)
- [16. Error Handling](#error-handling)
- [18. Event Delegation](#event-delegation)
- [19. Modules](#modules)
- [20. Memory Management ⭐⭐⭐](#memory-management)
- [21. Map, Set, WeakMap, WeakSet](#map-set-weakmap-weakset)

---

## Level 1 — Core JavaScript

### Variables & Scope

Let’s go through each of those concepts step by step, then explain why your specific code throws an error:

---

## 🔑 Difference between `var`, `let`, and `const`
- **`var`**
  - Function-scoped.
  - Hoisted and initialized as `undefined`.
  - Can be redeclared and reassigned.
- **`let`**
  - Block-scoped.
  - Hoisted but **not initialized** (exists in the Temporal Dead Zone until its declaration line).
  - Can be reassigned but not redeclared in the same scope.
- **`const`**
  - Block-scoped.
  - Must be initialized at declaration.
  - Cannot be reassigned (though objects/arrays can be mutated).

---

## 🔑 Function Scope vs Block Scope
- **Function scope**: Variables declared with `var` are accessible throughout the entire function, regardless of block boundaries.
- **Block scope**: Variables declared with `let` and `const` are only accessible inside the `{ ... }` block where they are defined.

```js
function demo() {
  if (true) {
    var x = 1;   // function-scoped
    let y = 2;   // block-scoped
  }
  console.log(x); // ✅ 1
  console.log(y); // ❌ ReferenceError
}
```

---

## 🔑 Lexical Scope
- Scope is determined by **where code is written**, not where it’s executed.
- Inner functions can access variables from their outer functions.

```js
function outer() {
  let a = 10;
  function inner() {
    console.log(a); // ✅ 10 (lexical scope)
  }
  inner();
}
outer();
```

---

## 🔑 Temporal Dead Zone (TDZ)
- The period between entering a scope and the actual variable declaration where `let` and `const` exist but are **not accessible**.
- Accessing them before initialization throws a **ReferenceError**.

```js
console.log(b); // ❌ ReferenceError (TDZ)
let b = 20;
```

---

## ❌ Why does this throw an error?
```js
console.log(a);
let a = 10;
```

- `a` is hoisted but **not initialized**.
- Between the start of the scope and the line `let a = 10`, `a` is in the **Temporal Dead Zone**.
- Attempting to access it before initialization results in a **ReferenceError**.

---

✅ In short:  
- `var` → hoisted, initialized as `undefined`.  
- `let` / `const` → hoisted but uninitialized, stuck in TDZ until declared.  
- Your code fails because `a` is accessed while still in the TDZ.  

---

### 6. Why does this behave differently?

For:

```js
console.log(a);
var a = 10;
```

the output is:

```text
undefined
```

It does **not** throw a `ReferenceError`.

The reason is **`var` hoisting**.

JavaScript effectively handles the code in two conceptual stages:

**Creation phase:**

```js
var a;
```

The variable `a` is created and initialized with `undefined`.

**Execution phase:**

```js
console.log(a); // undefined
a = 10;
```

So you can think of the original code as behaving roughly like:

```js
var a;
console.log(a);
a = 10;
```

> Important: JavaScript doesn't literally move the line `var a = 10` to the top. Rather, the binding for `a` is created before the code executes.

---

### 7. What exactly happens during JavaScript's creation/execution phases?

A simplified mental model is:

#### 1. Creation phase

Before executing your code, JavaScript's execution context is prepared.

For example:

```js
console.log(a);
var a = 10;

function greet() {
  console.log("Hello");
}
```

During the creation phase, JavaScript roughly sets up:

```text
a      → undefined
greet  → function object
```

So:

* `var` declarations are created and initialized to `undefined`.
* Function declarations are created and initialized with the actual function.
* `let` and `const` bindings are also created, but they remain **uninitialized** until execution reaches their declaration. This is the **Temporal Dead Zone (TDZ)**.

#### 2. Execution phase

JavaScript then executes statements from top to bottom:

```js
console.log(a); // undefined
var a = 10;

greet();        // Hello

function greet() {
  console.log("Hello");
}
```

Conceptually:

```text
Creation phase:
    a      → undefined
    greet  → function

Execution phase:
    console.log(a)  → undefined
    a = 10
    greet()          → "Hello"
```

### Compare `var`, `let`, and `const`

```js
console.log(a);
var a = 10;        // undefined
```

```js
console.log(b);
let b = 10;        // ReferenceError
```

```js
console.log(c);
const c = 10;      // ReferenceError
```

The difference is that `let` and `const` are in the **TDZ** between entering the scope and reaching their declaration.

A useful interview mental model is:

```text
             Creation phase
                   ↓
       ┌─────────────────────┐
       │ var a → undefined   │
       │ let b → uninitialized│
       │ const c → uninitialized│
       │ function → function │
       └─────────────────────┘
                   ↓
             Execution phase
                   ↓
       Code runs top → bottom
```

One nuance: **“creation phase” and “execution phase” are useful teaching models**, not necessarily literal two passes over the source code. The ECMAScript specification describes this in terms of execution contexts, environment records, declaration instantiation, and evaluation.


---

<a id="hoisting-deep"></a>
# 2. Hoisting — Deep

**8. What is hoisting?**  
Hoisting is the common term for declarations being processed when a scope is instantiated, before statements in that scope run. It does not mean JavaScript physically moves source lines. The observable behavior depends on the declaration type.

**9. Are `let` and `const` hoisted?**  
Their bindings are established when the lexical scope is instantiated, but they are uninitialized until the declaration is evaluated. They are therefore often described as hoisted but inaccessible in the TDZ.

**10. Predict the output:**
```js
console.log(a);
var a = 10;
function test() { console.log(a); }
test();
```
Output:
```text
undefined
10
```
The first read sees the top-level `var` binding initialized to `undefined`. The function reads the now-assigned value `10`.

**11. Predict the output:**
```js
var x = 10;
function test() {
  console.log(x);
  var x = 20;
}
test();
```
Output:
```text
undefined
```
The local `var x` is function-scoped and shadows the outer `x` throughout `test`. Its local binding is initialized to `undefined` before the function statements run.

**12. Why does question 11 print `undefined` rather than `10`?**  
Because the local `var x` declaration creates a function-scoped binding that shadows the global binding. The local binding is read before its assignment.

**13. Function declaration vs function expression hoisting?**  
A function declaration is initialized during declaration instantiation and can generally be called before its textual position:
```js
foo();
function foo() { console.log("foo"); }
```
A function expression is part of an assignment. The variable follows its own declaration rules; with `const`, it is in the TDZ until initialized:
```js
foo(); // ReferenceError
const foo = function () { console.log("foo"); };
```

<a id="closures"></a>
# 3. Closures ⭐⭐⭐

This is **very important** for a senior JavaScript interview.

**14. What is a closure?**  
A closure is a function together with the lexical environment needed to access variables from the scope in which it was created.

**15. Why can a closure remember variables after the outer function finishes?**  
The inner function retains access to its lexical environment. JavaScript keeps reachable bindings alive as long as they may still be used; the outer function's call ending does not invalidate them.

**16. Implement a counter using a closure.**
```js
function createCounter() {
  let count = 0;
  return function counter() {
    count += 1;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

**17. What is the output?**
```js
function outer() {
  let count = 0;
  return function () {
    count++;
    console.log(count);
  };
}
const fn1 = outer();
const fn2 = outer();
fn1();
fn1();
fn2();
fn1();
```
Output:
```text
1
2
1
3
```

**18. Why don't `fn1` and `fn2` share `count`?**  
Each call to `outer()` creates a new invocation and a distinct lexical environment. `fn1` closes over the first environment; `fn2` closes over the second.

**19. What are practical uses of closures?**  
Data privacy/encapsulation, counters and stateful functions, function factories, callbacks, event handlers, memoization, currying, and maintaining state between calls.

**20. Can closures cause memory leaks?**  
They can contribute to memory retention if they keep references to large objects or DOM nodes that are no longer needed. A closure is not inherently a leak; the issue is retaining reachable data unnecessarily.

**21. How can unnecessary memory retention be prevented?**  
Remove event listeners when finished, clear timers, release references, avoid capturing large objects unnecessarily, keep caches bounded, and inspect heap snapshots to find retaining paths.

<a id="event-loop"></a>
# 4. Event Loop ⭐⭐⭐

This is one of the most important areas for your Node.js transition.

**22. Explain the JavaScript event loop.**  
JavaScript runs synchronous work on a call stack. Asynchronous operations are handled by the host environment (browser APIs or Node.js/libuv). When work completes, its callbacks or promise reactions become eligible to run. The event loop coordinates when queued work is processed after the current stack is clear.

**23. Explain the call stack, APIs, callback queue, microtask queue, and event loop.**  
The call stack tracks currently executing functions. Browser/Node host APIs perform or coordinate timers, network and other asynchronous work. Task queues hold callbacks ready for a future turn. The microtask queue holds promise reactions and other microtasks. The event loop selects work when the stack is clear, with microtasks processed at defined checkpoints before the next task.

**24. Microtasks vs macrotasks/tasks?**  
Microtasks include promise reactions and `queueMicrotask()` callbacks. They are drained at a microtask checkpoint, generally before the next task. Tasks (often informally called macrotasks) include timer callbacks, many I/O callbacks, and event callbacks. Exact scheduling details differ between browsers and Node.js.

**25. Predict the output:**
```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```
Output:
```text
1
4
3
2
```
Synchronous statements run first, then the promise microtask, then the timer task.

**26. Why does the Promise callback run before `setTimeout`?**  
Promise reactions are microtasks. After the current synchronous task completes, the microtask queue is drained before the event loop proceeds to a timer task that is ready to run.

**27. Predict the output:**
```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => {
  console.log("C");
  Promise.resolve().then(() => console.log("D"));
});
console.log("E");
```
Output:
```text
A
E
C
D
B
```
The first promise reaction runs after synchronous execution and queues another microtask. That newly queued microtask is also processed before the timer task.

**28. What if a microtask continuously creates another microtask?**  
The microtask queue may never become empty. The host can be prevented from moving on to the next task or rendering opportunity.

**29. Can microtasks starve the event loop?**  
Yes. An endless chain of microtasks can starve timers, I/O callbacks, and rendering because the microtask checkpoint does not finish.

**30. Is JavaScript actually single-threaded?**  
JavaScript execution in a given agent is commonly single-threaded, but the overall runtime is not necessarily single-threaded. Browsers and Node use other threads and processes for I/O, workers, rendering, and runtime services.

**31. If JavaScript is single-threaded, how can Node handle thousands of requests?**  
Node uses non-blocking I/O and an event-driven architecture. The operating system and libuv handle or coordinate many I/O operations while the JavaScript thread continues processing other work. Some operations use libuv's thread pool. When an operation completes, its callback or promise continuation is scheduled. CPU-heavy synchronous JavaScript still blocks that event loop thread.

<a id="this-keyword"></a>
# 5. `this` ⭐⭐⭐

**32. What is `this`?**  
`this` is a value supplied to a function according to how the function is called (with important differences for arrow functions). It is not generally determined by where a normal function is defined.

**33. How is `this` determined?**  
For a normal function, common rules are: method call (`obj.fn()`) gives `obj`; `call`/`apply`/`bind` explicitly supply it; `new` creates and binds a new instance; otherwise it is `undefined` in strict mode (or the global object in non-strict classic scripts). Arrow functions capture `this` lexically.

**34. What does `obj.greet()` print?**  
It prints `John`, because the method is called with `obj` as its receiver.

**35. What happens with `const greet = obj.greet; greet();`?**  
The method is detached from its object, so it no longer receives `obj` as `this`. In strict mode, `this` is `undefined`, and reading `this.name` throws a `TypeError`. In a non-strict ordinary function, `this` may be the global object and the result is usually `undefined`.

**36. Difference between `call`, `apply`, and `bind`?**  
`call(thisArg, arg1, arg2)` invokes immediately with individual arguments. `apply(thisArg, [args])` invokes immediately with an array-like argument list. `bind(thisArg, ...args)` returns a new function with `this` and optionally leading arguments preset; it does not invoke immediately.

**37. Implement a basic `call(), apply(), and bind()`.**
```js
call(), apply(), and bind() are JavaScript methods used to control the value of this inside a function.

1. call()

Invokes the function immediately and accepts arguments individually.

const person = {
  name: "John"
};

function greet(city, country) {
  console.log(`Hello, I'm ${this.name} from ${city}, ${country}`);
}

greet.call(person, "Kolkata", "India");


Output:

Hello, I'm John from Kolkata, India

2. apply()

Invokes the function immediately but accepts arguments as an array.

const person = {
  name: "John"
};

function greet(city, country) {
  console.log(`Hello, I'm ${this.name} from ${city}, ${country}`);
}

greet.apply(person, ["Kolkata", "India"]);


Output:

Hello, I'm John from Kolkata, India

3. bind()

Does not invoke the function immediately. It returns a new function with this permanently bound.

const person = {
  name: "John"
};

function greet(city, country) {
  console.log(`Hello, I'm ${this.name} from ${city}, ${country}`);
}

const boundGreet = greet.bind(person, "Kolkata", "India");

boundGreet();


Output:

Hello, I'm John from Kolkata, India

Real-world Example
const user = {
  name: "Rahul",
  showName() {
    console.log(this.name);
  }
};

setTimeout(user.showName, 1000); // undefined (or window/global)

setTimeout(user.showName.bind(user), 1000); // Rahul


bind() is commonly used in event handlers, callbacks, and asynchronous code where this might be lost.

Quick Comparison
Method	Invokes Immediately	         Arguments
call()	✅ Yes	                     Separate values
apply()	✅ Yes	                     Array
bind()	❌ No (returns new function)	Separate values

Memory Trick:

call = Comma-separated arguments
apply = Array arguments
bind = Binds and returns a new function for later use
```
This is a simplified educational version. A production-quality polyfill must also handle constructor calls, function metadata, and other specification details.

**38. Why don't arrow functions have their own `this`?**  
Arrow functions do not create their own `this` binding. They resolve `this` from the surrounding lexical environment, which makes them useful for callbacks that should retain the outer context.

**39. Predict the normal/arrow method output.**  
`obj.normal()` prints `John`. `obj.arrow()` uses the `this` from the surrounding scope where the object literal was created, not `obj`; in a module/strict context this is generally `undefined`, so `this.name` can throw. In a classic non-strict script it may read a global `name` property instead.

**40. What does `this` point to inside a class?**  
In an instance method called as `instance.method()`, `this` is the instance. Class bodies execute in strict mode. A detached method has `this === undefined` unless it is bound or otherwise called with a receiver. Static methods receive the class constructor as `this` when called on the class.

<a id="prototypes-inheritance"></a>
# 6. Prototypes & Inheritance ⭐⭐⭐

## 41. What is a Prototype?

A prototype is an object that another object can inherit properties and methods from.

Think of it as a **parent object** that provides shared functionality.

### Example

```javascript
const person = {
  greet() {
    console.log("Hello");
  }
};

const john = Object.create(person);

john.greet(); // Hello
```

### Visualization

```text
john
 ↓
person (prototype)
```

---

## 42. What is the Prototype Chain?

The prototype chain is the path JavaScript follows when looking for a property or method.

If it doesn't find the property on the object itself, it searches its prototype, then the prototype's prototype, and so on until `null`.

### Visualization

```text
john
 ↓
person
 ↓
Object.prototype
 ↓
null
```

### Example

```javascript
const person = {
  greet() {
    console.log("Hello");
  }
};

const john = Object.create(person);

john.greet(); // Found on person
```

---

## 43. What is the prototype of `const obj = {};`?

Objects created using `{}` automatically inherit from `Object.prototype`.

### Example

```javascript
const obj = {};

console.log(Object.getPrototypeOf(obj) === Object.prototype);

// true
```

### Visualization

```text
obj
 ↓
Object.prototype
 ↓
null
```

---

## 44. What is `Object.prototype`?

`Object.prototype` is the top-level parent object for nearly all JavaScript objects.

It provides common methods such as:

- `toString()`
- `valueOf()`
- `hasOwnProperty()`

### Example

```javascript
const obj = {};

console.log(obj.toString());
```

Even though `obj` doesn't contain `toString()`, JavaScript finds it in `Object.prototype`.

### Visualization

```text
obj
 ↓
Object.prototype
     ├── toString()
     ├── hasOwnProperty()
     └── valueOf()
```

---

## 45. Difference Between `__proto__` and `prototype`

### `__proto__`

- Exists on objects.
- Points to the object's prototype.

```javascript
const obj = {};

console.log(obj.__proto__ === Object.prototype);

// true
```

### `prototype`

- Exists on constructor functions.
- Used when creating objects with `new`.

```javascript
function Person() {}

console.log(Person.prototype);
```

### Example

```javascript
function Person() {}

const john = new Person();
```

### Visualization

```text
john
 ↓ (__proto__)
Person.prototype
 ↓
Object.prototype
 ↓
null
```

### Quick Difference

| `__proto__` | `prototype` |
|------------|-------------|
| Found on objects | Found on functions |
| References object's prototype | Defines what instances inherit |
| Used during property lookup | Used by `new` operator |

---

## 46. Explain the `Person` Example

```javascript
function Person(name) {
  this.name = name;
}

const john = new Person("John");
```

When JavaScript executes:

```javascript
const john = new Person("John");
```

it performs the following steps:

### Step 1

Create an empty object.

```javascript
{}
```

### Step 2

Link the object to `Person.prototype`.

```text
john
 ↓
Person.prototype
```

### Step 3

Call the constructor function.

```javascript
Person.call(john, "John");
```

### Step 4

Return the newly created object.

### Visualization

```text
new Person("John")

        ↓

     john
       ↓
Person.prototype
       ↓
Object.prototype
       ↓
      null
```

---

## 47. Where Does `sayHello()` Live?

It lives on `Person.prototype`, not on individual objects.

### Example

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function () {
  console.log(`Hello ${this.name}`);
};
```

### Visualization

```text
john
 ↓
Person.prototype
     └── sayHello()
```

When you call:

```javascript
john.sayHello();
```

JavaScript finds `sayHello()` on the prototype.

---

## 48. Why Doesn't Every Instance Get a Separate `sayHello()` Copy?

Because all instances share the same prototype.

This saves memory.

### Example

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function () {
  console.log("Hello");
};

const john = new Person("John");
const alice = new Person("Alice");
```

### Visualization

```text
john ───┐
        │
alice ──┼──► Person.prototype
        │          │
bob ────┘          └── sayHello()
```

Only one copy of `sayHello()` exists.

---

## 49. Explain Prototype Inheritance

Prototype inheritance allows one object to inherit methods and properties from another object.

### Example

```javascript
const animal = {
  eat() {
    console.log("Eating...");
  }
};

const dog = Object.create(animal);

dog.eat();
```

### Output

```javascript
Eating...
```

### Visualization

```text
dog
 ↓
animal
 └── eat()
 ↓
Object.prototype
 ↓
null
```

If JavaScript cannot find `eat()` on `dog`, it checks `animal`.

---

## 50. ES6 Classes vs Prototype Inheritance

ES6 classes provide a cleaner syntax for working with JavaScript's prototype system.

### ES5 Syntax

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.sayHello = function () {
  console.log(`Hello ${this.name}`);
};
```

### ES6 Syntax

```javascript
class Person {
  constructor(name) {
    this.name = name;
  }

  sayHello() {
    console.log(`Hello ${this.name}`);
  }
}
```

### Under the Hood

Both create the same prototype chain.

```text
john
 ↓
Person.prototype
 ↓
Object.prototype
 ↓
null
```

### Interview Answer

ES6 classes are syntactic sugar over JavaScript's prototype-based inheritance. Methods defined inside a class are stored on the class's prototype, and the `extends` keyword creates prototype inheritance between classes. Internally, JavaScript still uses prototypes.

<a id="objects-references"></a>
# 7. Objects & References ⭐⭐⭐

**51. Primitive vs reference types?**  
Primitive values include `undefined`, `null`, booleans, numbers, bigints, strings, and symbols. They are immutable values. Objects (including arrays and functions) are reference values: variables hold references to objects, and multiple variables can refer to the same object.

**52. Explain the two assignment examples.**  
For primitives, `b = a` copies the value, so changing `b` does not change `a`; the first example prints `10`. For objects, `b = a` copies the reference, so both variables refer to the same object; changing `b.value` is visible through `a`, so the second example prints `20`.

**53. Why does `{} === {}` return `false`?**  
Each object literal creates a distinct object. Strict equality compares object identity, not structural contents.

**54. What is a shallow copy?**  
A shallow copy creates a new outer object or array but copies nested object references. Nested objects remain shared.

**55. What is a deep copy?**  
A deep copy recursively duplicates the relevant nested data so the copied structure does not share mutable nested objects with the original. The correct method depends on the data types and required semantics.

**56. `Object.assign({}, obj)` vs `{ ...obj }`?**  
Both create a shallow copy of enumerable own properties. `Object.assign` mutates its first argument and copies subsequent sources into it. Object spread creates a new object literal and copies the source's enumerable own properties. Neither preserves prototypes or property descriptors in the way a full clone might.

**57. Why are both shallow copies?**  
They copy property values as-is. If a property value is an object reference, that reference is copied rather than recursively cloning the nested object.

**58. Problems with `JSON.parse(JSON.stringify(obj))`?**  
It loses or changes values that JSON cannot represent faithfully: `undefined`, functions, symbols, bigint, `NaN`, infinities, and some special object types. Dates become strings; maps/sets and custom prototypes are not preserved; circular references throw; getters may run during serialization.

**59. What is `structuredClone()`?**  
It is a built-in structured-clone operation for supported data types. It handles circular references and many built-in types (such as dates, maps, sets, typed arrays, and blobs where supported), but it does not clone functions or arbitrary custom prototype behavior. It may also support transferring certain transferable objects.

<a id="array-methods"></a>
# 8. Array Methods ⭐⭐⭐

You specifically asked about these earlier, so expect questions around them.

**60. Difference among array methods?**  
- `map`: transforms every element and returns a new array of results.
- `filter`: returns a new array containing elements whose predicate is truthy.
- `forEach`: runs a callback for each present element; returns `undefined`.
- `reduce`: accumulates elements into one result.
- `find`: returns the first matching element, or `undefined`.
- `findIndex`: returns the first matching index, or `-1`.
- `some`: returns `true` if at least one element passes.
- `every`: returns `true` if all elements pass (also true for an empty array).

**61. `map()` vs `forEach()`?**  
Use `map()` when you need a transformed array. Use `forEach()` for side effects when you do not need a returned array. `map()` returns a new array; `forEach()` returns `undefined`.

**62. `map()` vs `reduce()`?**  
`map()` performs a one-to-one transformation and returns an array. `reduce()` can produce any accumulated result: a number, object, array, map, or other value.

**63. `find()` vs `filter()`?**  
`find()` returns the first matching element (or `undefined`). `filter()` returns an array of all matching elements, possibly empty.

**64. `some()` vs `every()`?**  
`some()` tests whether at least one element passes. `every()` tests whether all elements pass.

**65. `includes()` vs `indexOf()`?**  
`includes()` returns a boolean and uses SameValueZero comparison (so it can find `NaN`). `indexOf()` returns an index or `-1` and uses strict-equality-style comparison, so it cannot find `NaN`.

**66. `slice()` vs `splice()`?**  
`slice(start, end)` returns a shallow copy of a selected range and does not mutate the original. `splice(start, deleteCount, ...items)` changes the original array by removing, replacing, or inserting elements and returns the removed elements.

**67. `sort()` vs `toSorted()`?**  
`sort()` sorts the array in place and returns that same array. `toSorted()` returns a sorted copy and leaves the original unchanged. Both use string ordering by default unless a comparator is provided.

**68. Which common array methods mutate the original?**  
Mutating methods include `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`, and `copyWithin`. Non-mutating examples include `map`, `filter`, `slice`, `concat`, `toSorted`, `toReversed`, and `with`.

**69. What is wrong with `numbers.sort()` for `[10, 2, 5, 1]`?**  
Without a comparator, values are sorted as strings by UTF-16 code units, not numerically. The result is `[1, 10, 2, 5]`.

**70. Explain `numbers.sort((a, b) => a - b)`.**  
The comparator returns a negative value when `a` should precede `b`, positive when `b` should precede `a`, and zero when they are equal for sorting purposes. Subtracting produces ascending numeric order.

<a id="reduce-deep"></a>
# 9. Reduce — Deep

An architect-level interviewer may give you problems rather than ask "what is reduce?"

**71. Sum `[1, 2, 3, 4]` using reduce.**
```js
const sum = [1, 2, 3, 4].reduce((total, n) => total + n, 0);
console.log(sum); // 10
```

**72. Find maximum using reduce.**
```js
const max = [3, 9, 2, 7].reduce(
  (currentMax, n) => Math.max(currentMax, n),
  -Infinity
);
console.log(max); // 9
```
For an empty array, `-Infinity` is a useful identity if that is the desired result; otherwise validate that the array is non-empty.

**73. Count occurrences.**
```js
const counts = ["a", "b", "a", "c", "b", "a"].reduce((acc, item) => {
  acc[item] = (acc[item] ?? 0) + 1;
  return acc;
}, {});
// { a: 3, b: 2, c: 1 }
```
For untrusted keys, consider `Object.create(null)` or a `Map`.

**74. Convert an array to an object indexed by ID.**
```js
const usersById = users.reduce((acc, user) => {
  acc[user.id] = user;
  return acc;
}, {});
// Or: const usersById = Object.fromEntries(users.map(user => [user.id, user]));
```

**75. Group users by department.**
```js
const grouped = users.reduce((acc, user) => {
  (acc[user.department] ??= []).push(user);
  return acc;
}, {});
```

**76. Implement `groupBy()`.**
```js
function groupBy(items, getKey) {
  return items.reduce((groups, item) => {
    const key = getKey(item);
    (groups[key] ??= []).push(item);
    return groups;
  }, {});
}

const byDepartment = groupBy(users, user => user.department);
```
For arbitrary key values (including objects), use a `Map` instead of a plain object.

<a id="functions-deep"></a>
# 10. Functions — Deep

**77. Function declaration vs expression?**  
A declaration defines a named function and is initialized during declaration instantiation. An expression creates a function as part of an expression and is assigned or passed like a value; its availability depends on the binding containing it.

**78. Arrow vs normal function?**  
Arrow functions have lexical `this`, no own `arguments`, and cannot be used as constructors. Normal functions have call-dependent `this`, their own `arguments` (unless otherwise affected), and can be constructors when constructible.

**79. What are first-class functions?**  
Functions are values: they can be assigned to variables, passed as arguments, returned from other functions, and stored in data structures.

**80. What is a higher-order function?**  
A function that accepts one or more functions as arguments, returns a function, or both. Examples include `map`, `filter`, and `setTimeout`.

**81. What is a callback?**  
A function passed to another function so it can be invoked later or at a chosen point in an operation.

**82. What is currying?**  
Currying transforms a function taking multiple arguments into a chain of functions, each taking one (or fewer) argument(s). For example, `sum(a, b, c)` becomes `sum(a)(b)(c)`.

**83. Implement `sum(1)(2)(3)`.**
```js
const sum = a => b => c => a + b + c;
console.log(sum(1)(2)(3)); // 6
```

**84. What is partial application?**  
Partial application creates a function by fixing some arguments of an existing function, leaving the remaining arguments to be supplied later.

**85. Currying vs partial application?**  
Currying changes a multi-argument function into a sequence of single-argument functions. Partial application fixes some arguments and returns a function for the remaining arguments; it does not require one argument per call.

**86. What is an IIFE?**  
An Immediately Invoked Function Expression is a function expression called immediately after it is created:
```js
(function () {
  const privateValue = 1;
})();
```

**87. Why were IIFEs common before ES modules?**  
They created a private function scope, avoided leaking variables into the global scope, and provided a way to encapsulate module-like code before native module systems were widely available.

# 11. Rest vs Spread

88. Difference between:

```js
...
```

when used as rest and spread.

89. Example:

```js
function sum(...numbers) {}
```

90. Example:

```js
const newArray = [...arr];
```

91. Can you use spread to make a deep copy?

**Answer: No.**

It's shallow.

---

<a id="destructuring"></a>
# 12. Destructuring

**92. Array destructuring?**  
It extracts values by position:
```js
const [first, second] = [10, 20];
```

**93. Object destructuring?**  
It extracts properties by name:
```js
const { name, age } = user;
```

**94. Difference between `{ name }` and `{ name: userName }`?**  
The first creates a variable named `name`. The second reads the `name` property but stores it in a variable named `userName`.

**95. How do default values work?**  
A default is used when the property value is `undefined`, not when it is `null`:
```js
const { name = "Unknown" } = user;
```

**96. Nested destructuring?**
```js
const {
  address: { city = "Unknown" } = {}
} = user;
```
The fallback `{}` prevents an error if `address` is missing or `undefined`.

<a id="equality"></a>
# 13. Equality ⭐

**97. `==` vs `===`?**  
`==` performs abstract equality comparison and may convert types. `===` performs strict equality without converting different types.

**98. Why is `0 == false` true?**  
Loose equality converts the boolean `false` to numeric `0`, so the numeric values compare equal.

**99. Why is `0 === false` false?**  
The operands have different types (`number` and `boolean`), and strict equality does not coerce them.

**100. What is type coercion?**  
Type coercion is converting a value from one type to another. It can be explicit (`Number("5")`) or implicit (as in `"5" == 5`).

**101. `null == undefined` vs `null === undefined`?**  
`null == undefined` is `true` as a specific rule of loose equality. `null === undefined` is `false` because they are different types.

**102. Predict `[] == false`.**  
It is `true`. The boolean becomes `0`; the empty array is converted to the empty string, then to numeric `0`; the numbers compare equal.

**103. Predict `"" == false`.**  
It is `true`. The boolean becomes numeric `0`, and the empty string also converts to numeric `0`.

<a id="promise"></a>
# 14. Promise ⭐⭐⭐

Very important for Node.

**104. What is a Promise?**  
A Promise is an object representing the eventual success or failure of an asynchronous operation. It lets code register reactions for fulfillment or rejection.

**105. Promise states?**  
`pending` means neither fulfilled nor rejected. `fulfilled` means completed successfully with a value. `rejected` means completed unsuccessfully with a reason. A settled promise is fulfilled or rejected and cannot change state again.

**106. `.then()`, `.catch()`, `.finally()`?**  
`.then(onFulfilled, onRejected)` registers reactions and returns a new Promise. `.catch(onRejected)` is shorthand for `.then(undefined, onRejected)`. `.finally(callback)` runs after settlement regardless of outcome and normally preserves the original value or rejection unless the callback throws or returns a rejected Promise.

**107. `Promise.all`, `allSettled`, `race`, `any`?**  
- `Promise.all`: fulfills with all values when all fulfill; rejects as soon as one rejects.
- `Promise.allSettled`: waits for every input to settle and returns status/value-or-reason records.
- `Promise.race`: settles with the first input to settle, fulfillment or rejection.
- `Promise.any`: fulfills with the first fulfilled input; rejects with `AggregateError` if all inputs reject (or with an empty-input aggregate error).

**108. What if one Promise fails inside `Promise.all()`?**  
The returned Promise rejects with that rejection reason as soon as a rejection is observed. Other operations are not automatically cancelled and may continue running.

**109. When use `Promise.allSettled()`?**  
When every operation should be allowed to finish and the caller needs each outcome, such as a batch of independent requests where partial success is useful.

**110. Implement a Promise-based retry mechanism.**
```js
async function retry(operation, attempts = 3, delayMs = 0) {
  if (attempts < 1) throw new RangeError("attempts must be at least 1");

  let lastError;
  for (let attempt = 1; attempt <= attempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      if (attempt < attempts && delayMs > 0) {
        await new Promise(resolve => setTimeout(resolve, delayMs));
      }
    }
  }
  throw lastError;
}

// Usage: retry(() => fetchSomething(), 3, 500)
```
Only retry operations that are safe to repeat, or use idempotency protections. Production implementations often use exponential backoff, jitter, and cancellation.

**111. What happens when an async function returns `10`?**
```js
async function test() { return 10; }
console.log(test());
```
It logs a Promise that will fulfill with `10`, not the number directly. Use `test().then(console.log)` or `console.log(await test())` inside an async context.

<a id="async-await"></a>
# 15. Async/Await ⭐⭐⭐

**112. Is async/await synchronous or asynchronous?**  
An async function executes synchronously until it reaches an `await` (or returns/throws). At an `await`, it suspends that async function and resumes later through Promise scheduling. It does not block the JavaScript thread while waiting.

**113. What does an async function always return?**  
A Promise. A returned value fulfills that Promise; a thrown error rejects it.

**114. Sequential awaits vs `Promise.all()`?**  
Separate sequential awaits wait for the first operation to finish before starting the next expression if the Promise-producing call is inside each `await`. `Promise.all([promise1, promise2])` waits for both while allowing both operations to be in progress concurrently.

**115. Which is faster and why?**  
For independent operations, starting them together and awaiting `Promise.all()` is generally faster because their waiting periods overlap. If one operation depends on the previous result, sequential awaits are required. Concurrency should also respect rate limits and resource limits.

**116. What is the problem with three independent sequential requests?**  
The code waits for `getUsers()` before starting `getProducts()`, and waits for that before starting `getOrders()`. This adds their latencies together unnecessarily.

**117. Rewrite using `Promise.all()`.**
```js
async function getData() {
  const [users, products, orders] = await Promise.all([
    getUsers(),
    getProducts(),
    getOrders()
  ]);
  return { users, products, orders };
}
```
If one rejects, `Promise.all()` rejects; use `allSettled()` if each result must be handled independently.

<a id="error-handling"></a>
# 16. Error Handling

**118. `throw`, try/catch, and Promise rejection?**  
`throw` raises an exception. `try/catch` handles exceptions thrown during the synchronous execution of its `try` block and can also catch a rejection when it is awaited inside that block. A Promise rejection represents asynchronous failure and is handled with `.catch()` or `try/catch` around `await`.

**119. Does the shown try/catch catch the error thrown inside `setTimeout`?**  
No. The callback runs later, after the surrounding `try` block has completed. The outer catch cannot catch an exception thrown in that later callback. Handle errors inside the callback or use a Promise that rejects and await it.

**120. How does async/await error handling work?**  
If an awaited Promise rejects, `await` throws the rejection reason at that point in the async function. A surrounding `try/catch` can catch it. An uncaught error causes the async function's returned Promise to reject.

# 17. Debounce vs Throttle ⭐⭐⭐

Very relevant to React/frontend.

121. What is debounce?

Debounce executes a function only after it has not been called for a specified delay.

```js
call; call; call; // If calls occur before the delay, each reset the timer
// The function runs once after the calls stop
```

122. What is throttle?

Throttle executes a function at most once during each specified time interval.

```js
call; call; call; // Calls continue to arrive
// The function executes at fixed intervals, once per interval
```

123. When would you use debounce?

Examples:

```text
Search box
API calls
```

Use debounce when you want to wait until activity stops, for example after a user finishes typing.

124. When would you use throttle?

Examples:

```text
Scroll
Resize
Mouse movement
```

Use throttle when you want regular updates while activity continues, for example while scrolling or moving the mouse.

125. Implement debounce from scratch.

```js
function debounce(fn, delay) {
  let timerId;

  function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  }

  debounced.cancel = () => {
    clearTimeout(timerId);
    timerId = undefined;
  };

  return debounced;
}
```

126. Implement throttle from scratch.

```js
function throttle(fn, wait) {
  let lastExecution = 0;
  let timerId = null;
  let lastArgs;
  let lastThis;

  function throttled(...args) {
    const now = Date.now();
    const remaining = wait - (now - lastExecution);

    lastArgs = args;
    lastThis = this;

    if (remaining <= 0) {
      if (timerId) {
        clearTimeout(timerId);
        timerId = null;
      }

      lastExecution = now;
      fn.apply(lastThis, lastArgs);
    } else if (!timerId) {
      timerId = setTimeout(() => {
        lastExecution = Date.now();
        timerId = null;
        fn.apply(lastThis, lastArgs);
      }, remaining);
    }
  }

  throttled.cancel = () => {
    clearTimeout(timerId);
    timerId = null;
  };

  return throttled;
}
```

127. How would you cancel a pending debounce?

Store the timer ID and expose a cancel method:

```js
function debounce(fn, delay) {
  let timerId;

  function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(this, args), delay);
  }

  debounced.cancel = () => {
    clearTimeout(timerId);
    timerId = undefined;
  };

  return debounced;
}

const save = debounce(saveData, 300);
save.cancel();
```

---

<a id="event-delegation"></a>
# 18. Event Delegation

**128. What is event bubbling?**  
After an event occurs on an element, it propagates upward through its ancestors during the bubbling phase (for events that bubble).

**129. What is event capturing?**  
The event travels from the outer ancestors down toward the target during the capture phase. A listener can be registered for capture with `{ capture: true }`.

**130. What is event delegation?**  
Register one listener on a common ancestor and use the event target to determine which descendant triggered the event.

**131. Why is event delegation useful?**  
It reduces the number of listeners, works for descendants added later, and centralizes handling. It is especially useful for lists or dynamic UI.

Example:
```js
const list = document.querySelector("#users");

list.addEventListener("click", event => {
  const item = event.target.closest("li");
  if (!item || !list.contains(item)) return;
  console.log("Clicked:", item.textContent);
});
```

**132. `event.target` vs `event.currentTarget`?**  
`target` is the element where the event originated (or was dispatched). `currentTarget` is the element whose listener is currently executing.

<a id="modules"></a>
# 19. Modules

**133. CommonJS vs ES Modules?**  
CommonJS uses `require()` and `module.exports`/`exports`, traditionally loading modules synchronously in Node.js. ES Modules use static `import` and `export`, support live bindings, and have a standardized module structure with static analysis. Node supports both, subject to file extensions and package configuration.

**134. Default vs named export?**  
A module can have one default export, imported with any local name:
```js
export default function greet() {}
import greet from "./greet.js";
```
Named exports are imported by their exported names (unless aliased):
```js
export const value = 1;
import { value } from "./module.js";
```

**135. What is tree shaking?**  
A build optimization that removes unused exports/code when the bundler can safely determine they are not needed. Static ES module structure helps enable it; side effects can limit removal.

**136. What is a circular dependency?**  
Two or more modules depend on each other, directly or through a chain, creating a cycle in the dependency graph.

**137. How can circular dependencies cause problems?**  
A module may access another module's export before it is initialized or fully evaluated. CommonJS can expose partially initialized exports; ES Modules have live bindings and may throw a `ReferenceError` if a lexical export is accessed before initialization. Refactor shared logic into a third module or invert dependencies where appropriate.

<a id="memory-management"></a>
# 20. Memory Management ⭐⭐⭐

This is a good architect-level topic.

**138. How does JavaScript manage memory?**  
The engine allocates memory for values and objects and automatically reclaims memory that is no longer reachable, primarily through garbage collection. Exact algorithms are engine-specific.

**139. What is garbage collection?**  
Automatic reclamation of memory occupied by objects that can no longer be reached by the program. Modern engines commonly use reachability-based tracing collectors, with generational and incremental techniques.

**140. What is a memory leak?**  
Memory that is no longer useful to the application but remains reachable, so the garbage collector cannot reclaim it.

**141. Common causes?**  
Unremoved event listeners, uncleared timers, retained closures, accidental global references, unbounded caches, detached DOM nodes retained by JavaScript, and long-lived references to large data.

**142. How investigate a frontend memory leak?**  
Reproduce the issue, record heap snapshots before and after repeated actions, compare retained objects and retaining paths, inspect event listeners/timers and detached DOM nodes, monitor memory over time, and verify that memory returns toward baseline after cleanup. Use browser performance and memory profiling tools.

**143. What is WeakMap?**  
A collection of key/value pairs whose keys must be objects (or non-registered symbols where supported by the current specification). Its keys are weakly held, so the map does not keep a key object alive solely because it is a key.

**144. Map vs WeakMap?**  
`Map` accepts keys of any value type, is iterable, exposes `size`, and strongly retains its keys. `WeakMap` has weak keys, is not iterable, has no `size`, and is useful for metadata associated with object lifetimes.

**145. Why can't you iterate over a WeakMap?**  
Weak references make membership dependent on garbage collection, which is nondeterministic. Exposing iteration or size would reveal unstable garbage-collection state.

<a id="map-set-weakmap-weakset"></a>
# 21. Map, Set, WeakMap, WeakSet

**146. Object vs Map?**  
Objects are primarily records with string/symbol property keys and prototype behavior. `Map` supports keys of any type, preserves insertion order, has direct `size`, and provides clear collection methods. Use objects for structured records and maps for dynamic key/value collections.

**147. Array vs Set?**  
Arrays are ordered indexed collections that allow duplicates and support positional operations. Sets store unique values and provide efficient membership-oriented operations.

**148. When use Set?**  
Use it to enforce uniqueness, remove duplicates, and test membership:
```js
const unique = [...new Set([1, 2, 2, 3, 3, 4])];
// [1, 2, 3, 4]
```

**149. Map vs WeakMap?**  
See question 144: `Map` is iterable and strongly retains keys; `WeakMap` has weak object keys and cannot be enumerated.

**150. Set vs WeakSet?**  
`Set` stores unique values of any type and is iterable. `WeakSet` stores weakly held objects (and supported non-registered symbols), is not iterable, and is useful for tracking object membership without keeping those objects alive.

# 22. Symbols

151. What is a `Symbol`?

`Symbol` is a primitive value that represents a unique identifier.

```js
const one = Symbol("description");
const two = Symbol("description");

one === two; // false
```

The description is only useful for debugging; it does not affect uniqueness.

152. Why would you use a Symbol?

Use Symbols to create unique constants or property keys and avoid name collisions.

```js
const STATUS = {
  loading: Symbol("loading"),
  success: Symbol("success"),
  error: Symbol("error")
};
```

Symbols also implement language protocols, such as `Symbol.iterator`, and can be registered globally with `Symbol.for()`:

```js
const key = Symbol.for("app.user");
Symbol.keyFor(key); // "app.user"
```

153. Why are Symbols useful for unique object keys?

Each `Symbol()` call creates a new, unique value, even if two symbols use the same description.

```js
const key1 = Symbol("key");
const key2 = Symbol("key");

const obj = {};
obj[key1] = "first";
obj[key2] = "second";

obj[key1]; // "first"
obj[key2]; // "second"
```

Symbol properties do not collide with string properties or appear in `Object.keys()` or `JSON.stringify()`. They are discoverable through `Object.getOwnPropertySymbols()` and `Reflect.ownKeys()`.

---

# 23. Iterators & Generators — Deep

For an architect-level interviewer, these are worth knowing.

154. What is an iterator?

An iterator is an object that exposes a sequence through a `next()` method.

```js
const iterator = [10, 20, 30][Symbol.iterator]();

iterator.next(); // { value: 10, done: false }
iterator.next(); // { value: 20, done: false }
iterator.next(); // { value: 30, done: false }
iterator.next(); // { value: undefined, done: true }
```

An iterable provides an iterator through `object[Symbol.iterator]()`.

155. What does an iterator need to implement?

```js
next()
```

It needs a `next()` method that returns the next result.

```js
const iterator = {
  index: 0,

  next() {
    if (this.index < 3) {
      return { value: this.index++, done: false };
    }

    return { value: undefined, done: true };
  }
};
```

156. What does `next()` return?

```js
{
  value: ...,
  done: ...
}
```

`value` contains the current or final value. `done` is `false` while iteration can continue and `true` after it finishes.

```js
{ value: 1, done: false }
{ value: undefined, done: true }
```

157. What is a generator?

```js
function* generator() {
  yield 1;
  yield 2;
  yield 3;
}
```

A generator is a function that pauses and resumes execution through `yield`. Calling it does not execute it immediately; it returns an iterator.

```js
const iterator = generator();

iterator.next(); // { value: 1, done: false }
iterator.next(); // { value: 2, done: false }
iterator.next(); // { value: 3, done: false }
iterator.next(); // { value: undefined, done: true }
```

158. Difference between `yield` and `return`.

`yield` pauses the generator and makes its result `done: false`, allowing execution to continue later.

```js
function* example() {
  yield 1;
  yield 2;
}
```

`return` finishes the generator and makes the current result `done: true`.

```js
function* example() {
  yield 1;
  return 2;
}

const iterator = example();
iterator.next(); // { value: 1, done: false }
iterator.next(); // { value: 2, done: true }
```

`yield` can also receive a value passed by the next call to `next()`.

```js
function* example() {
  const value = yield "waiting";
  return value;
}

const iterator = example();
iterator.next();         // { value: "waiting", done: false }
iterator.next("result"); // { value: "result", done: true }
```

159. Where could generators be useful?

Generators are useful for custom iteration, lazy sequences, pagination, infinite sequences, state machines, data pipelines, and step-by-step workflows.

```js
function* range(start, end) {
  for (let value = start; value <= end; value++) {
    yield value;
  }
}

[...range(1, 3)]; // [1, 2, 3]
```

---

# 24. Advanced Output Questions ⭐⭐⭐

These are especially good practice.

### Question 1

```js
var x = 1;

function foo() {
  console.log(x);
  var x = 2;
}

foo();
```

What happens?

Output:

```text
undefined
```

`var x` inside `foo` is hoisted and creates a local variable. Its assignment happens after `console.log()`, so the local `x` is initially `undefined`.

---

### Question 2

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 0);
}
```

Output?

Then:

> How would you make it print `0 1 2`?

The original output is:

```text
3
3
3
```

Each timeout closes over the same function-scoped `i`. The loop finishes with `i === 3` before the callbacks execute.

Use `let` to create a separate binding for each iteration:

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 0);
}
```

Output:

```text
0
1
2
```

Alternatively, capture `i` by passing it as an argument:

```js
for (var i = 0; i < 3; i++) {
  setTimeout(i => console.log(i), 0, i);
}
```

---

### Question 3

```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => {
    console.log(i);
  }, 0);
}
```

Why is this different from `var`?

It prints:

```text
0
1
2
```

`let` creates a new lexical binding for each loop iteration. The `var` example has one shared function-scoped variable, so every timeout reads the final value.

---

### Question 4

```js
console.log("start");

setTimeout(() => console.log("timeout"), 0);

Promise.resolve().then(() => console.log("promise"));

console.log("end");
```

Explain the exact execution order.

Output:

```text
start
end
promise
timeout
```

Execution order:

1. `console.log("start")` runs synchronously.
2. The timer callback is queued as a macrotask.
3. The promise callback is queued as a microtask.
4. `console.log("end")` runs synchronously.
5. The promise microtask runs before the timer macrotask.

Therefore, `"promise"` appears before `"timeout"`.

---

### Question 5

```js
const obj = {
  value: 10,

  getValue() {
    return this.value;
  }
};

const fn = obj.getValue;

console.log(fn());
```

Why?

In strict mode or an ES module, calling `fn()` without a receiver returns `undefined`:

```text
undefined
```

Assigning `obj.getValue` to `fn` does not preserve the object as `this`. The call is now a plain function call, so `this` is `undefined` in strict mode.

You can preserve the receiver with `bind()`:

```js
const fn = obj.getValue.bind(obj);
console.log(fn()); // 10
```

---

### Question 6

```js
const obj = {
  value: 10,

  getValue: () => this.value
};

console.log(obj.getValue());
```

Why is this different?

An arrow function does not have its own `this`; it captures `this` from the surrounding lexical scope.

The object literal does not create a new lexical scope for the arrow function, so `this` does not become `obj`. In an ES module or strict script, the surrounding top-level `this` is not `obj`, so the result is commonly `undefined`.

In a browser script, the surrounding top-level `this` may refer to the global object. Use a normal method when `this` should refer to the object:

```js
const obj = {
  value: 10,

  getValue() {
    return this.value;
  }
};

obj.getValue(); // 10
```

---

# 25. Coding Questions You Should Be Able to Implement

For a 4+ year developer, I would practice these **without looking at Google**:

### Easy/Medium

* `map()`
* `filter()`
* `reduce()`
* `find()`
* `forEach()`
* `includes()`
* `debounce()`
* `throttle()`
* `deepClone()`
* `flattenArray()`
* `flattenObject()`
* `groupBy()`
* `uniqueArray()`

### Medium/Advanced

* `Promise.all()`
* `Promise.race()`
* `Promise.any()`
* Retry mechanism
* Concurrency limiter
* Memoization function
* Currying
* Partial application
* `Function.prototype.bind`
* Event emitter
* LRU cache
* Custom `map/filter/reduce`

---

# 26. Very Important: Memoization

Since we were discussing React's `useMemo`, your interviewer could connect it back to **JavaScript memoization**.

Question:

> "What is memoization?"

Example:

```js
function memoize(fn) {
  // implement
}

const expensive = memoize((n) => {
  console.log("calculating...");
  return n * n;
});

expensive(5);
expensive(5);
```

Expected:

```text
calculating...
25
25
```

The second call should use the cached result.

Then expect:

> "How would you handle multiple arguments?"

And:

> "What problems can an unlimited memoization cache cause?"

That's where you can discuss **memory growth / cache eviction**, which connects nicely to architecture.

---

# 27. JavaScript + React Questions

Because your background is React, the interviewer may deliberately connect JavaScript fundamentals to React.

### Question

Why does this cause unnecessary rendering?

```jsx
<Child user={{ name: "John" }} />
```

Answer involves:

```text
Object reference
       ↓
new object every render
       ↓
different reference
       ↓
props appear changed
```

---

### Another

Why might this cause a memoized child to render?

```jsx
<Child onClick={() => handleClick()} />
```

What happens with:

```jsx
<Child onClick={handleClick} />
```

This leads directly into:

```text
React.memo
useCallback
referential equality
```

---

# 28. The "Architect" Questions

These are the questions I'd especially prepare for your particular interviewer.

### Scenario 1

> Your Node API receives 1,000 requests/sec. One request performs a CPU-heavy calculation. What happens to other requests?

Think:

```text
Node event loop
       ↓
CPU-heavy synchronous code
       ↓
Event loop blocked
       ↓
other requests wait
```

Then discuss:

```text
Worker Threads
Child Processes
Separate services
Queues
Horizontal scaling
```

---

### Scenario 2

> You have 10 independent APIs to call. Would you use 10 `await`s sequentially?

Why/why not?

---

### Scenario 3

> A React page has 50,000 records and becomes slow. What would you investigate?

Expected discussion:

```text
Rendering
Filtering
Sorting
Memoization
Virtualization
Pagination
Network
Bundle size
```

---

### Scenario 4

> Your Node application memory keeps increasing. What could be happening?

Discuss:

```text
Memory leaks
Global references
Closures
Timers
Event listeners
Caches
Large objects
Database connections
```

---

### Scenario 5

> Why can Node handle many I/O requests despite JavaScript being single-threaded?

This is a **must-know** question for your transition.

You should be able to explain:

```text
JavaScript thread
      ↓
Event loop
      ↓
Non-blocking I/O
      ↓
OS / libuv
      ↓
Callback / Promise
      ↓
Event loop
```

---

# Your Priority List

Don't try to memorize all 150+ questions at once.

For **your interview**, I'd rank them:

### 🔴 Must know deeply

1. Scope
2. Hoisting
3. Closures
4. `this`
5. Event loop
6. Promises
7. Async/await
8. `call/apply/bind`
9. Prototypes
10. Objects & references
11. Shallow vs deep copy
12. Array methods
13. `map/filter/reduce`
14. Debounce/throttle
15. Event bubbling/capturing
16. Memory leaks
17. Map/Set
18. JavaScript + React rendering
19. Node event loop
20. Error handling

### 🟡 Know reasonably well

* Generators
* Iterators
* Symbols
* WeakMap/WeakSet
* Modules
* Currying
* Partial application
* IIFE
* Proxy/Reflect

### 🟢 Good to know

* Typed arrays
* ArrayBuffer
* Atomics
* SharedArrayBuffer
* Web Workers
* Worker Threads

---

## Most important advice for your interview

Because your interviewer is **architect-level**, don't answer questions only with definitions.

For example, don't say:

> "`useCallback` caches a function."

Instead, demonstrate the underlying JavaScript concept:

```text
Function created
      ↓
New function reference
      ↓
Props comparison
      ↓
React.memo
      ↓
Potential unnecessary child render
```

Likewise, don't just say:

> "Node is single-threaded."

Explain **what is single-threaded** and how **libuv, OS-level I/O, and the thread pool** allow Node to handle asynchronous work.

That's the level of reasoning that will make your transition from **React developer → full-stack developer** convincing.

# Complete Answer Key

The original core JavaScript scope answers are collected here. The advanced topic answers appear directly under their topic headings above.

## 1. Core JavaScript, scope, and hoisting

**1. What is the difference between `var`, `let`, and `const`?**  
`var` is function-scoped (or global-scoped when declared at the top level of a classic script), can be redeclared and reassigned, and is initialized to `undefined` during declaration instantiation. `let` is block-scoped, can be reassigned but not redeclared in the same lexical scope, and is unavailable in its temporal dead zone (TDZ) before initialization. `const` is block-scoped, must be initialized when declared, and cannot be reassigned. A `const` object or array can still have its contents mutated.

**2. What is function scope vs block scope?**  
Function scope means a binding is available throughout its containing function; `var` uses this scope. Block scope means a binding is available only inside its enclosing `{}` block; `let` and `const` use block scope.

**3. What is lexical scope?**  
Lexical scope is determined by where a function is defined in the source code. An inner function can access bindings in its outer lexical environments, even when called from somewhere else.

**4. What is the temporal dead zone?**  
The TDZ is the period after entering a lexical scope but before a `let` or `const` binding is initialized. Reading the binding during this period throws a `ReferenceError`.

**5. Why does `console.log(a); let a = 10;` throw?**  
The lexical binding for `a` exists from the start of the scope but remains uninitialized until the declaration is evaluated. The read occurs in the TDZ, so JavaScript throws a `ReferenceError`.

**6. Why does `console.log(a); var a = 10;` print `undefined`?**  
The `var` binding is created and initialized to `undefined` before normal statement execution. The assignment to `10` happens only when execution reaches the declaration.

**7. What happens during creation/declaration instantiation and execution?**  
Before a scope's statements execute, JavaScript establishes the relevant bindings. `var` bindings are initialized to `undefined`; function declarations are initialized with their function objects; lexical `let`/`const` bindings are created but remain uninitialized until their declaration executes. Then statements execute in order. “Creation phase” and “execution phase” are teaching shorthand for specification mechanisms, not literal source-code rewriting.
