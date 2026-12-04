# What is the Temporal Dead Zone?

## 🗣️ How I'd Explain It in the Interview

"The Temporal Dead Zone is the period between the start of a scope and the point where a `let`, `const` or `class` declaration is executed. During that time, the variable already exists, because it was hoisted in the creation phase, but it hasn't been initialized. So any access, reading or writing, throws a ReferenceError: 'Cannot access before initialization'.

It's called **temporal** because it depends on **when** the code runs, not **where** it's written. For example, a function can use a `const` declared below it, and that works fine as long as the function is *called* after the declaration has run.

An important effect: if a block declares its own `let` variable with the same name as an outer one, the inner one hides the outer one for the **whole block**, even before its declaration line. So accessing it early throws an error instead of using the outer value. That's also the proof that `let` and `const` are hoisted.

`var` has no TDZ, because it's initialized with `undefined` right away. The TDZ was introduced in ES6 to catch use-before-initialization bugs with a clear error, and to make `const` reliable, so a `const` is never seen as `undefined` first and its real value later.

**In practice**, I declare variables at the top of their scope. In real projects, the most common place I've seen TDZ errors is **circular imports** in ES modules, where one module uses another's `const` or `class` before it has been initialized."

---

## 📌 Key Points

- **TDZ** = time between the box being **created** (creation phase) and **filled** (declaration line runs)
- Applies to `let`, `const`, `class`; **not** to `var` or function declarations
- **Reading OR writing** in the TDZ → ReferenceError
- **Temporal** = depends on **when** code runs, not **where** it's written
- An inner `let`/`const` hides the outer variable for the **whole block**, even while empty (**shadowing**)

```
CREATION PHASE                        EXECUTION PHASE
[box created: EMPTY] ─────── TDZ ───────► let x = ... ──► [box: filled]
```

## 💻 Key Examples

```js
// TDZ basic
console.log(a); // ❌ ReferenceError
let a = 1;
```

```js
// Temporal: depends on WHEN it runs
function greet() { return message; }
const message = "Hello";
console.log(greet()); // ✅ "Hello": called after initialization
```

```js
// Inner variable hides the outer one
let a = 1;
{
  console.log(a); // ❌ ReferenceError, NOT 1
  let a = 2;
}
```

```js
// Function vs class
new Car1();         // ✅ works: function declaration is fully hoisted
function Car1() {}

new Car2();         // ❌ ReferenceError: class is in the TDZ
class Car2 {}
```

## 🧠 Rules

1. If a block/function declares its own `let`/`const`, the outer variable with the same name is **invisible** in that whole scope
2. If the declaration line hasn't run yet → **ReferenceError**
3. The right side of `=` is evaluated **before** the box is filled → `let y = y + 1` fails
4. `let`/`const` **never** give `undefined` before their declaration. It's either an error or the value
5. Hoisting moves only the **declaration**, never the **value**

## ⚠️ `typeof` Special Case

| Code | Result |
|---|---|
| `typeof neverDeclared` | ✅ `"undefined"` (safe) |
| `typeof x` (x is `let`, in TDZ) | ❌ ReferenceError |
| `typeof y` (y is `var`, before declaration) | ✅ `"undefined"` |

## 🏫 Memory Trick: Classroom

- Class starts → teacher writes all names in the register (**creation phase**)
- Rahul's name is in the register, but he arrives at 10:30 (**declaration line**)
- Teacher calls "Rahul!" at 10:00 → *"he's in my register but not here yet"* → **ERROR**
- She does **not** call the other Rahul from outside the class

## ❓ Questions the Interviewer Can Ask

<details>
<summary><b>Does var have a TDZ?</b></summary>

No. `var` is initialized with `undefined` in the creation phase, so it can be read before its declaration.
</details>

<details>
<summary><b>Is the TDZ about position in the code or about time?</b></summary>

Time. What matters is whether the declaration has **executed** before the access **executes**. A function written above a `let` can use it if it's called after the declaration runs.
</details>

<details>
<summary><b>Why did ES6 introduce the TDZ?</b></summary>

To catch use-before-initialization bugs with a clear error instead of a silent `undefined`, and to make `const` reliable: it should only ever have one value.
</details>

<details>
<summary><b>Is typeof safe for a variable in the TDZ?</b></summary>

No. `typeof` is safe for **undeclared** variables (returns `"undefined"`), but throws a ReferenceError for variables in the TDZ.
</details>

<details>
<summary><b>"Cannot access 'X' before initialization" in a Vite/webpack app, but the code looks correct. What do you check?</b></summary>

**Circular imports.** One module is using another module's `const`/`class` export before it's initialized. Trace the import chain (tools like `madge` can find cycles) and break the cycle, for example by moving the shared code into a separate module.
</details>

<details>
<summary><b>Do default parameters have a TDZ?</b></summary>

Yes. Parameters are initialized left to right:

```js
function f(a = b, b = 2) {} // ❌ ReferenceError: b is in the TDZ
function g(a = 1, b = a) {} // ✅ fine
```
</details>

<details>
<summary><b>What is shadowing?</b></summary>

When an inner scope declares a variable with the same name as an outer one. The inner one **hides** the outer one inside that scope, but doesn't change it. With `let`/`const`, the outer one is hidden even while the inner one is still in the TDZ.
</details>

## 📝 Practice

```js
function hello() { console.log(name); }
hello();
let name = "Aman";
```
<details>
<summary>Answer</summary>

`ReferenceError`. `hello()` runs before `let name` is initialized. (If `hello()` were called after the `let` line, it would print `Aman`.)
</details>

```js
let x = 10;
function test() {
  console.log(x);
  if (true) { let x = 20; }
}
test();
```
<details>
<summary>Answer</summary>

`10`. The inner `x` belongs only to the `if` block; the function scope has no `x`, so the global one is used.
</details>

```js
var a = 1;
{
  console.log(a);
  var a = 2;
}
console.log(a);
```
<details>
<summary>Answer</summary>

`1`, then `2`. `var` ignores the block, so there's only **one** `a`. The value `2` is assigned on its own line, not hoisted.
</details>

```js
const user = "Ravi";
{
  const user = "Neha";
  console.log(user);
}
console.log(user);
```
<details>
<summary>Answer</summary>

`Neha`, then `Ravi`. Two separate boxes; the inner one only shadows the outer one inside the block.
</details>

```js
console.log(typeof a);
console.log(typeof b);
let b = 5;
```
<details>
<summary>Answer</summary>

`"undefined"`, then `ReferenceError`. `typeof` is safe for undeclared `a`, but not for `b` in the TDZ.
</details>

```js
let y = 5;
{
  let y = y + 1;
  console.log(y);
}
```
<details>
<summary>Answer</summary>

`ReferenceError`. The right side reads the **inner** `y`, which is still empty.
</details>

```js
let score = 50;
if (true) {
  score = 100;
  let score = 0;
}
console.log(score);
```
<details>
<summary>Answer</summary>

`ReferenceError`. **Writing** in the TDZ also throws. The last line never runs.
</details>

```js
let count = 1;
{
  let count = 2;
  {
    console.log(count);
    let count = 3;
  }
}
```
<details>
<summary>Answer</summary>

`ReferenceError`. The innermost block has its own `count`, still in the TDZ, so the engine never looks at the outer ones.
</details>