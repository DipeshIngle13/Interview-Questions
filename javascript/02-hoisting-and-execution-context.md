# What is hoisting? What is an execution context, and what happens in its creation and execution phases?

## 🗣️ How I'd Explain It in the Interview

"Hoisting is JavaScript's behavior where variable and function declarations are processed before the code runs, so they can be accessed in their scope before the line where they're declared.

To explain why that happens, I need to explain the **execution context**. An execution context is the environment where JavaScript code runs. It holds the variables and functions for that code, a reference to the outer scope, and the value of `this`.

There are two main types:
- The **global execution context**, which is created once when the script starts.
- A **function execution context**, which is created every time a function is called, not when it's defined.

These are managed with the **call stack**. When a function is called, its context is pushed onto the stack, and when it returns, it's popped off.

Every execution context goes through **two phases**.

**The first is the creation phase.** Before running any code, the engine scans it and sets up memory for all the declarations:
- `var` variables are created and initialized with `undefined`.
- Function declarations are stored with their full body.
- `let`, `const` and `class` are created but left uninitialized. That's the Temporal Dead Zone.

For a function context, parameters and the `arguments` object are also set up in this phase.

**The second is the execution phase.** The code runs line by line, values are assigned to the variables, and each function call creates a new execution context.

So hoisting is really the result of the creation phase. The code isn't physically moved to the top. Memory is just set up before execution starts.

A practical example: if I call a function declaration before it's defined, it works, because the whole function was stored in the creation phase. But if I call a function expression stored in a `var` before its line, I get `TypeError: is not a function`, because at that point the variable is only `undefined`. And if it's stored in a `const`, I get a ReferenceError because of the TDZ.

Also, only declarations are hoisted, not assignments. So `console.log(a)` before `var a = 5` prints `undefined`, not `5`.

**In practice**, I always declare variables before using them and prefer `let` and `const`, so mistakes show up as clear errors instead of silent `undefined` values."

---

## 📌 Key Points

**Hoisting**
- **Definition:** declarations are processed before the code runs, so they can be accessed before the line where they're declared
- Only **declarations** are hoisted, not **assignments**
- Code is **not** physically moved to the top

**Execution Context**
- **Global EC** → created once when the script starts
- **Function EC** → created **every time a function is called**
- Holds variables/functions, a link to the outer scope, and `this`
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

## ❓ Questions the Interviewer Can Ask

<details>
<summary><b>A function and a variable have the same name. Which gets printed first?</b></summary>

```js
console.log(foo);
var foo = "I am a variable";
function foo() { return "I am a function"; }
console.log(foo);
```

**Output:**
```
ƒ foo() { return "I am a function"; }
I am a variable
```

- **Creation phase:** the function wins, so the box holds the function (a `var` alone never overwrites a function)
- **Execution phase:** `var foo = "..."` is an assignment, so it overwrites the function
- A log **before** the assignment → **function**; a log **after** it → **variable value**

**Variations:**
```js
var foo;
function foo() {}
console.log(foo); // ƒ foo() {}  → no assignment, function stays

let foo = 10;
function foo() {} // ❌ SyntaxError: let doesn't allow redeclaration
```

**Say:** "In the creation phase the function declaration takes priority over `var`, so a log before the assignment prints the function. When execution reaches the assignment, it overwrites the function, so a log after it prints the value. With `let`, it would be a SyntaxError."
</details>

<details>
<summary><b>Is the code physically moved to the top?</b></summary>

No. In the creation phase, the engine registers declarations in memory before executing anything. "Moved to the top" is just a way of describing the effect.
</details>

<details>
<summary><b>Why does calling a function expression early give TypeError, but let gives ReferenceError?</b></summary>

A function expression in a `var` is `undefined` at that point, so calling it is calling `undefined()`, which is a **TypeError**. A `let`/`const` is in the TDZ, so even reading it throws a **ReferenceError**.
</details>

<details>
<summary><b>How many execution contexts are created if a function is called 3 times?</b></summary>

Three, one per call, plus the one global context. Each call has its own variables, which is why local variables don't leak between calls.
</details>

<details>
<summary><b>What is created in the global execution context?</b></summary>

The global object (`window` in browsers), `this` pointing to the global object (in a classic script), and memory for all top-level declarations.
</details>

<details>
<summary><b>What is the call stack, and what is a stack overflow?</b></summary>

A LIFO structure that tracks execution contexts. Calling a function pushes a context; returning pops it. Recursion without a base case keeps pushing until `RangeError: Maximum call stack size exceeded`.
</details>

<details>
<summary><b>Do arrow functions get an arguments object?</b></summary>

No. Arrow functions don't have their own `arguments` or `this`; they use the ones from the outer scope.
</details>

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