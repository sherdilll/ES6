# ⚙️ ES6 Features – Code Examples & Study Notes

A concise guide covering all **important ES6 (ECMAScript 2015)** features with simple, working JavaScript examples.

---

## 🟢 1. `let` and `const`
```js
let name = "Divesh";
const age = 22;

name = "D.K."; // ✅ allowed
// age = 23; ❌ Error: const can't be reassigned

console.log(name, age);
```

---

## ⚡ 2. Arrow Functions
```js
const add = (a, b) => a + b;
console.log(add(5, 3)); // 8
```

---

## 💬 3. Template Literals
```js
const user = "Divesh";
const message = `Hello ${user}, welcome to ES6!`;
console.log(message);
```

---

## 🧩 4. Destructuring (Arrays & Objects)
```js
// Array destructuring
const colors = ["red", "green", "blue"];
const [first, , third] = colors;
console.log(first, third); // red blue

// Object destructuring
const person = { name: "Divesh", age: 22 };
const { name, age } = person;
console.log(name, age);
```

---

## ⚙️ 5. Default Parameters
```js
function greet(name = "Guest") {
  console.log(`Hello, ${name}!`);
}

greet();       // Hello, Guest!
greet("Divesh"); // Hello, Divesh!
```

---

## 🌀 6. Spread and Rest Operators
```js
// Spread - expand array
const arr = [1, 2, 3];
const newArr = [...arr, 4, 5];
console.log(newArr);

// Rest - collect arguments
function sum(...nums) {
  return nums.reduce((a, b) => a + b);
}
console.log(sum(1, 2, 3, 4)); // 10
```

---

## 🧱 7. Enhanced Object Literals
```js
const name = "Divesh";
const age = 22;

const user = {
  name,
  age,
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
};

user.greet();
```

---

## 🏫 8. Classes
```js
class Person {
  constructor(name) {
    this.name = name;
  }

  speak() {
    console.log(`Hi, I'm ${this.name}`);
  }
}

const p = new Person("Divesh");
p.speak();
```

---

## 📦 9. Modules (import / export)

**math.js**
```js
export const add = (a, b) => a + b;
export const sub = (a, b) => a - b;
```

**main.js**
```js
import { add, sub } from './math.js';
console.log(add(10, 5), sub(10, 5));
```

---

## ⏳ 10. Promises
```js
const fetchData = new Promise((resolve, reject) => {
  setTimeout(() => resolve("Data loaded"), 1000);
});

fetchData.then(data => console.log(data));
```

---

## 🧿 11. Symbols
```js
const id = Symbol("id");
const user = {
  [id]: 123,
  name: "Divesh"
};

console.log(user[id]); // 123
```

---

## 🔁 12. Iterators and for...of Loops
```js
const nums = [10, 20, 30];
for (const n of nums) {
  console.log(n);
}
```

---

## ⚙️ 13. Generators
```js
function* counter() {
  let i = 0;
  while (i < 3) yield i++;
}

for (const n of counter()) {
  console.log(n);
}
```

---

## 🗺️ 14. Map and Set
```js
// Map
const map = new Map();
map.set("name", "Divesh");
console.log(map.get("name"));
map.delete("name");

// Set
const set = new Set([1, 2, 2, 3]);
set.add(4);
console.log(set); // {1, 2, 3, 4}
```

---

## 🧠 15. WeakMap and WeakSet
```js
let obj = { id: 1 };
const wm = new WeakMap();
wm.set(obj, "meta info");
console.log(wm.get(obj));

let user1 = { name: "Divesh" };
const ws = new WeakSet();
ws.add(user1);
console.log(ws.has(user1));
```

---

## 🧩 16. New Methods (Array, String, Number, Object)
```js
// Array
console.log([1, 2, 3].includes(2)); // true

// String
console.log("Hello".startsWith("He")); // true

// Number
console.log(Number.isInteger(42)); // true

// Object
const a = { name: "Divesh" };
const b = { age: 22 };
console.log(Object.assign({}, a, b)); // merge objects
```

---

## 🧾 Summary

This guide covers all major ES6 concepts:
- `let` and `const`
- Arrow functions
- Template literals
- Destructuring
- Default parameters
- Spread & Rest
- Enhanced object literals
- Classes
- Modules
- Promises
- Symbols
- Iterators & Generators
- Map, Set, WeakMap, WeakSet
- New Array, String, Number, and Object methods

---

### 💡 Author
**Divesh Kumar**  
A concise learning resource for JavaScript (ES6) ✨
