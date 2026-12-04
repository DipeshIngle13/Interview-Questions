# What is the difference between var, let and const?

## 🗣️ How I'd Explain It in the Interview

"`var`, `let` and `const` are all used to declare variables in JavaScript, but they behave differently in four main areas: scope, hoisting, redeclaration and reassignment.

**First, scope.**
- `var` is function-scoped, so it's visible anywhere inside the function, even outside the block where it was declared.
- `let` is block-scoped, so it only exists inside the curly braces where it's declared.
- `const` is also block-scoped, just like `let`.

**Second, hoisting.** All three are hoisted, but differently.
- `var` is hoisted and initialized with `undefined`, so if I access it before the declaration, I get `undefined` instead of an error.
- `let` is hoisted but not initialized. It stays in the Temporal Dead Zone, and accessing it early throws a ReferenceError.
- `const` behaves the same as `let` here.

**Third, redeclaration.**
- `var` can be redeclared in the same scope, which can silently overwrite values in large files.
- `let` and `const` can't be redeclared. That's a SyntaxError.

**Fourth, reassignment.**
- `var` and `let` can be reassigned.
- `const` can't be reassigned, and it must be initialized when it's declared. One important point: `const` protects the binding, not the value. So if a `const` holds an object or an array, I can still change its contents, like pushing to the array. If I need real immutability, I'd use something like `Object.freeze`.

There's also a small difference at the global level: a top-level `var` becomes a property of the `window` object, while `let` and `const` don't.

A classic example that shows the scope difference is a loop with `setTimeout`. With `var`, it prints `3 3 3`, because there's only one shared variable, and by the time the callbacks run the loop has finished. With `let`, it prints `0 1 2`, because each iteration gets its own copy of the variable.

**In my projects**, I use `const` by default, `let` only when the value really needs to change, and I avoid `var` completely. It makes the code more predictable, and errors show up clearly instead of failing silently."

---

## 📋 Comparison

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Hoisting | Yes, set to `undefined` | Yes, but in TDZ | Yes, but in TDZ |
| Redeclare | ✅ | ❌ SyntaxError | ❌ SyntaxError |
| Reassign | ✅ | ✅ | ❌ TypeError |
| Initializer required | ❌ | ❌ | ✅ |
| `window` property | ✅ | ❌ | ❌ |

## 💻 Key Examples

```js
console.log(x); // undefined
var x = 1;

console.log(y); // ReferenceError
let y = 2;

const arr = [1];
arr.push(2);    // ✅ works
arr = [3];      // ❌ TypeError
```

```js
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 0 1 2
```

## 🧠 Loop Output Rules

1. `setTimeout` runs **after** all normal code
2. A callback reads the variable **when it runs**, not when it's created
3. Declared **outside the loop** or with **`var`** → one shared box
4. `let`/`const` **inside the loop** → new box each iteration

## ⚠️ Remember

- `let`/`const` **are** hoisted. They're just not initialized (TDZ)
- **Redeclare** = `let x; let x;` | **Reassign** = `x = 5`
- `for (const i = 0; i < 3; i++)` ❌ fails | `for (const item of arr)` ✅ works

## ❓ Questions the Interviewer Can Ask

<details>
<summary><b>Are let and const hoisted?</b></summary>

Yes. They're hoisted but not initialized, so they stay in the TDZ until their declaration line. Proof:

```js
let x = "outer";
function f() {
  console.log(x); // ReferenceError, not "outer"
  let x = "inner";
}
```
If the inner `x` weren't hoisted, this would print `"outer"`.
</details>

<details>
<summary><b>If a const object can be changed, what's the point of const?</b></summary>

It guarantees the **reference** never changes, so the code is easier to reason about, and accidental reassignment is prevented. For real immutability, use `Object.freeze` (shallow), spread-based updates, or Immer.
</details>

<details>
<summary><b>How was the loop problem solved before let?</b></summary>

With an IIFE that creates a new scope for each iteration:

```js
for (var i = 0; i < 3; i++) {
  (function (j) {
    setTimeout(() => console.log(j));
  })(i);
}
```
</details>

<details>
<summary><b>Why wasn't var simply fixed instead of adding let?</b></summary>

Backward compatibility. Changing `var` would break millions of existing websites.
</details>

<details>
<summary><b>Is there a performance difference?</b></summary>

No meaningful difference. Choose based on correctness and readability.
</details>

<details>
<summary><b>"const makes things immutable, so use it everywhere." Do you agree?</b></summary>

"I agree with using `const` by default, but not with the reason. `const` makes the **binding** immutable, not the **value**: I can still change an object's properties. For real immutability I'd use `Object.freeze` or Immer. And when a value really needs to change, `let` is the right choice."
</details>

## 📝 Practice

```js
let count = 0;
for (let i = 0; i < 3; i++) {
  count = i;
  setTimeout(() => console.log(i, count));
}
```
<details>
<summary>Answer</summary>

`0 2`, `1 2`, `2 2`. `i` is new each iteration, `count` is shared.
</details>

```js
console.log("start");
for (var i = 1; i <= 3; i++) setTimeout(() => console.log(i));
console.log("end", i);
```
<details>
<summary>Answer</summary>

`start`, `end 4`, `4`, `4`, `4`
</details>