# What is hoisting? What is an execution context, and what happens in its creation and execution phases?

## 🎯 Interview Answer

**Hoisting**
- **Definition:** JavaScript's behavior where variable and function declarations are processed before the code runs, so they can be accessed in their scope before the line where they are declared
- **Why:** in the creation phase, memory is allocated for all declarations
  - `var` → hoisted and initialized with `undefined`
  - `function` declaration → hoisted with its full body
  - `let` / `const` / `class` → hoisted but uninitialized (TDZ)
- Only **declarations** are hoisted, not **assignments**
- Code is **not** physically moved to the top

**Execution Context**
- The environment where JS code runs
- Holds variables/functions, a link to the outer scope, and `this`
- **Global EC** → created once when the script starts
- **Function EC** → created **every time a function is called**
- Managed by the **call stack** (last in, first out)

**Two Phases**
- **Creation phase** → memory is set up before any code runs
- **Execution phase** → code runs line by line and values are assigned

## 📋 Creation Phase: What Each Box Gets

| Declaration | Value in creation phase |
|---|---|
| `var x` | `undefined` |
| `let x` / `const x` | uninitialized (TDZ) |
| `function foo() {}` | whole function |
| `var foo = function(){}` | `undefined` |
| `class A {}` | uninitialized (TDZ) |

## 💻 Key Examples

```js
console.log(a);       // undefined
console.log(greet()); // "Hello"
console.log(b);       // ReferenceError

var a = 10;
let b = 20;
function greet() { return "Hello"; }
```

```js
sayHi();  // ✅ "Hi"
function sayHi() { console.log("Hi"); }

sayBye(); // ❌ TypeError: sayBye is not a function
var sayBye = function () {};

sayOk();  // ❌ ReferenceError
const sayOk = () => {};
```

## 🧠 Rules

1. The creation phase checks **where** a variable is declared, not **whether** that line runs
2. Function beats `var` in the creation phase; an assignment overwrites it in the execution phase
3. Only the **declaration** is hoisted, not the **assignment**
4. Only **function declarations** are fully hoisted; expressions and arrow functions are not

## ⚠️ Error Types

| Error | When |
|---|---|
| **ReferenceError** | Variable doesn't exist, or is in the TDZ |
| **TypeError** | Variable exists but is used wrongly (`undefined()`, reassigning a `const`) |
| **SyntaxError** | Invalid code (redeclaring a `let`, `const` without a value) |

## 📚 Call Stack

```
                  ┌─────────┐
                  │  greet  │
┌─────────┐       ├─────────┤       ┌─────────┐
│ Global  │  →    │ Global  │  →    │ Global  │
└─────────┘       └─────────┘       └─────────┘
 script starts    greet() called    greet returned
```
- Too many calls without returning → `RangeError: Maximum call stack size exceeded`

## 📝 Practice

```js
console.log(add(2, 3));
var add = function (x, y) { return x + y; };
```
<details>
<summary>Answer</summary>

`TypeError: add is not a function`. `add` is `undefined`, and the code calls it.
</details>

```js
var x = 1;
function show() {
  console.log(x);
  if (false) { var x = 2; }
}
show();
```
<details>
<summary>Answer</summary>

`undefined`. `var x` is hoisted to the top of `show` even though the `if` never runs.
</details>

```js
var a = 1;
function a() {}
console.log(a);
```
<details>
<summary>Answer</summary>

`1`. The function wins in the creation phase, then `a = 1` overwrites it in the execution phase.
</details>