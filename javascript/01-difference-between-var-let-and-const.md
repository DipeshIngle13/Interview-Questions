# What is the difference between var, let and const?

## 📋 Comparison

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Hoisting | Yes, set to `undefined` | Yes, but in TDZ | Yes, but in TDZ |
| Redeclare | ✅ | ❌ SyntaxError | ❌ SyntaxError |
| Reassign | ✅ | ✅ | ❌ TypeError |
| Initializer required | ❌ | ❌ | ✅ |
| `window` property | ✅ | ❌ | ❌ |

## 🎯 Interview Answer

**Scope**
- `var` → function-scoped
- `let` → block-scoped
- `const` → block-scoped

**Hoisting**
- `var` → hoisted and set to `undefined`, so early access gives `undefined`
- `let` → hoisted but in TDZ, so early access throws ReferenceError
- `const` → hoisted but in TDZ, so early access throws ReferenceError

**Reassignment**
- `var` → can reassign
- `let` → can reassign
- `const` → cannot reassign, but object/array contents can change (protects the **binding**, not the **value**)

**In practice:** `const` by default, `let` when the value changes, never `var`.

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