# What is the difference between == and ===?

## 🗣️ How I'd Explain It in the Interview

"Both operators compare values, but they handle types differently.

`===` is **strict equality**. It checks both the type and the value, with no conversion. If the types are different, it immediately returns false.

`==` is **loose equality**. If the types are different, it first converts them using type coercion, and then compares. For example, `5 === '5'` is false, but `5 == '5'` is true, because the string is converted to a number.

The coercion rules can give surprising results. `0 == ''` is true, `0 == '0'` is true, but `'' == '0'` is false, so `==` isn't even consistent. And `[] == ![]` is true, because the array and the boolean both end up converted to `0`.

There are a few special cases. `null == undefined` is true, but neither is equal to anything else, not even `0`. `NaN` isn't equal to anything, including itself. And objects are compared by **reference**, not content, with both operators, so two objects with the same properties are only equal if they're the same object in memory.

**In practice**, I always use `===`, and we enforce it with ESLint's `eqeqeq` rule. If I need to compare values of different types, I convert them explicitly with `Number()` or `String()`. The one exception some teams allow is `value == null`, which checks for both `null` and `undefined` in one go."

---

## 📋 Comparison

| | `==` (loose) | `===` (strict) |
|---|---|---|
| Checks type? | Converts if different | Different type → `false` |
| Type coercion | ✅ Yes | ❌ No |
| `5 == "5"` | `true` | `false` |
| `null == undefined` | `true` | `false` |
| Objects | By reference | By reference |
| Use in practice | Avoid (except `x == null`) | ✅ Always |

## 🧠 The `==` Formula

> **Left or right doesn't matter. The TYPE decides.** `"10" == 10` and `10 == "10"` give the same result.
> 🎯 The target is usually a **number**: whatever isn't a number gets converted.

| Step | Check | What to do |
|---|---|---|
| **1** | Same type? | Compare like `===` ✅ |
| **2** | `null` or `undefined`? | `null == undefined` → **true**; with anything else → **false** (never converted) |
| **3** | A **boolean**? | Convert it to a number: `true → 1`, `false → 0` |
| **4** | An **object/array** vs a primitive? | Convert it to a primitive |
| **5** | **String vs number**? | Convert the string to a number |

**Repeat until both sides have the same type**, then compare.

**Special rules:**
- `NaN` is not equal to anything, including itself
- Both sides objects → compared by **reference**, no conversion

### Multi-step chains

```
true == "1"
→ boolean → number       1 == "1"
→ string → number        1 == 1
→ true ✅
```

```
[] == ![]
→ ![] is false           [] == false
→ boolean → number       [] == 0
→ array → string         "" == 0
→ string → number        0 == 0
→ true ✅
```

## 🔄 Conversion Cheat Sheet

**Object/array → primitive:**

| Value | Becomes |
|---|---|
| `[]` | `""` |
| `[5]` | `"5"` |
| `[1, 2]` | `"1,2"` |
| `{}` | `"[object Object]"` |

**Anything → number** (`Number(value)`):

| Value | Number | | Value | Number |
|---|---|---|---|---|
| `""` | `0` | | `true` | `1` |
| `" "` | `0` | | `false` | `0` |
| `"42"` | `42` | | `null` | `0` |
| `"  42  "` | `42` | | `undefined` | **`NaN`** |
| `"abc"` | `NaN` | | `[]` | `0` |
| `"1,2"` | `NaN` | | `[5]` | `5` |
| `{}` | `NaN` | | `[1, 2]` | `NaN` |

> ⚠️ `Number(null)` → `0`, but `Number(undefined)` → `NaN`. Even so, in `==` **neither** is converted (Step 2).

## 💻 Key Examples

```js
// String vs number
1 == "1"            // true   → "1" → 1
1 === "1"           // false  → different types

// Boolean
true == 1           // true   → true → 1
true == 2           // false  → true → 1, and 1 ≠ 2
true == "true"      // false  → 1 == NaN
false == "0"        // true   → 0 == "0" → 0 == 0

// Empty values
0 == ""             // true
0 == "0"            // true
"" == "0"           // false  → both strings, compared as text

// Arrays and objects
[] == 0             // true   → "" → 0
[5] == 5            // true   → "5" → 5
[1, 2] == 12        // false  → "1,2" → NaN
[] == ""            // true   → "" == ""
[0] == false        // true   → [0] == 0 → "0" == 0 → 0 == 0
({}) == "[object Object]" // true
[] == ![]           // true
```

## 🕳️ null and undefined

```js
null == undefined   // true   → special rule
null === undefined  // false  → different types
null == 0           // false  → null is never converted in ==
undefined == 0      // false  → undefined is never converted in ==
null == false       // false  → false → 0, but null == 0 is false
undefined == false  // false
null >= 0           // true   → relational operators DO convert null → 0
```

## 🏠 Objects: Compared by Reference

```js
const a = { name: "Ravi" };
const b = { name: "Ravi" };
const c = a;            // NOT a copy: same object

a == b    // false → different objects in memory
a === c   // true  → same object

c.name = "Neha";
console.log(a.name);    // "Neha" → proof that a and c are the same object

[1, 2] === [1, 2]       // false → two different arrays
```

```
a ──┐
    ├──► 🏠 #1 { name: "Ravi" }
c ──┘
b ──────► 🏠 #2 { name: "Ravi" }
```

- `{}` or `[]` creates a **new object**
- `=` copies only the **reference** (address), not the object

## 🔢 NaN

**What it is:** "Not a Number", the result of an invalid number operation. JavaScript doesn't throw an error; it gives `NaN`.

```js
Number("abc")    // NaN
Number("1,2")    // NaN
"hello" * 2      // NaN
0 / 0            // NaN
Math.sqrt(-1)    // NaN
undefined + 1    // NaN

1 / 0            // Infinity → NOT NaN
Number("")       // 0        → NOT NaN
```

**`typeof NaN`** → `"number"` (it's a special value of the number type)

**Why `NaN !== NaN`?**
`Number("abc")` and `0 / 0` are both NaN, but they aren't the "same thing". Both just mean "something went wrong", and two different failures can't be considered equal. This rule comes from the **IEEE 754** number standard, so other languages behave the same way.

**Any comparison with NaN is false:**
```js
NaN == NaN     // false
NaN === NaN    // false
NaN == 0       // false
NaN == undefined // false
NaN > 5        // false
NaN < 5        // false

NaN != NaN     // true  ← inequality returns true
NaN !== 5      // true
```

**NaN spreads:**
```js
NaN + 5              // NaN
NaN * 0              // NaN
Math.max(1, NaN, 3)  // NaN
```

**How to check for NaN:**
```js
x === NaN            // ❌ always false
Number.isNaN(x)      // ✅ best way
Object.is(x, NaN)    // ✅

isNaN("abc")         // true 😬 global isNaN converts first. Avoid it
Number.isNaN("abc")  // false ✅ it's a string, not NaN

[NaN].indexOf(NaN)   // -1   (uses ===)
[NaN].includes(NaN)  // true ✅
```

**Real-world: "₹NaN" in a cart**
```js
const price = product.price;      // undefined from the API 😬
const total = price * quantity;   // NaN → UI shows "Total: ₹NaN"

// Fix:
const total = Number.isFinite(price) ? price * quantity : 0;
```
`Number.isFinite` rejects `NaN`, `Infinity` and non-numbers in one check.

## ⚙️ Internal Working

- `===` uses the spec's **IsStrictlyEqual** algorithm: different types → false; same type → compare values; objects → same reference?
- `==` uses **IsLooselyEqual**: it converts one side and runs `==` again, recursively, until both have the same type. The 5-step formula above is a simplified version of it.
- Object → primitive uses **ToPrimitive**: it tries `valueOf()` first, then `toString()`. An array's `toString()` joins its elements with commas, so `[1,2] → "1,2"` and `[] → ""`.
- **`Object.is()`** is like `===` except: `Object.is(NaN, NaN)` → **true**, `Object.is(+0, -0)` → **false**.

## 🏭 Real-World Use Cases

- **Form inputs are always strings:** `input.value` gives `"5"`, not `5`. Use `Number(input.value) === 5`.
- **API type mismatches:** the backend sends `id: 101` in one place and `"101"` in another. `===` exposes the mismatch, so you normalize the data.
- **`value == null` idiom:** checks for both `null` and `undefined` at once.
- **React** compares state and dependency arrays with `Object.is`, so a new object/array on every render makes `useEffect` run every time.

## ⚠️ Remember

- `==` **also** checks type. It only converts when the types are **different**
- `===` **never** converts: different type → `false`, done
- `if (2)` is a truthy check; `2 == true` is a number comparison → `false`
- `==` is not consistent: `0 == ""`, `0 == "0"`, but `"" != "0"`
- `null` and `undefined` are **never converted** in `==`
- `c = a` does **not** copy an object

## ✅ Best Practices

- Always use `===` and `!==`; enforce with ESLint's `eqeqeq` rule
- Convert explicitly: `Number()`, `String()`, `Boolean()`. Don't rely on hidden coercion
- `value == null` is the only acceptable `==`, and only if the team agrees
- Use `Number.isNaN()`, not the global `isNaN()`
- Use `Number.isFinite()` before doing maths with external data
- TypeScript catches most type mismatches at compile time

## ❓ Questions the Interviewer Can Ask

<details>
<summary><b>Is === faster than ==?</b></summary>

Slightly, in theory, because there's no conversion, but the difference is negligible. The real reason to use `===` is **predictability**.
</details>

<details>
<summary><b>Does == check the type?</b></summary>

Yes. If the types are the same, `==` behaves exactly like `===`. The only difference is when types are **different**: `==` converts, `===` returns false.
</details>

<details>
<summary><b>When is it acceptable to use ==?</b></summary>

Only `value == null`, which checks for both `null` and `undefined`. ESLint's `eqeqeq` rule with the `"smart"` option allows it.
</details>

<details>
<summary><b>What is the difference between Object.is and ===?</b></summary>

Two cases: `Object.is(NaN, NaN)` is `true` (`===` gives false), and `Object.is(+0, -0)` is `false` (`===` gives true). Everything else is the same.
</details>

<details>
<summary><b>Why is NaN not equal to itself? How do you check for it?</b></summary>

NaN represents an invalid result, and two different failures (like `Number("abc")` and `0/0`) can't be assumed equal. This comes from the IEEE 754 standard. Check with `Number.isNaN(x)` or `Object.is(x, NaN)`, never `x === NaN`, and avoid the global `isNaN()` because it converts first.
</details>

<details>
<summary><b>How do you compare two objects by content?</b></summary>

Loop over the keys for flat objects, or use lodash's `isEqual` for nested ones. `JSON.stringify(a) === JSON.stringify(b)` is a quick hack, but it fails if keys are in a different order, and it doesn't handle `undefined`, functions or `Date` correctly.
</details>

<details>
<summary><b>Why is null == 0 false, but null >= 0 true?</b></summary>

`==` has a special rule: `null` is only equal to `undefined` and is never converted. Relational operators like `>=` convert `null` to `0`, so `0 >= 0` is true.
</details>

<details>
<summary><b>Production bug: find() returns undefined with a select dropdown value</b></summary>

```js
const id = select.value;                    // "3" (always a string)
products.find(p => p.id === id);            // ❌ 3 === "3" → false
products.find(p => p.id === Number(id));    // ✅ fix: convert explicitly
```
Switching to `==` would hide the bug instead of fixing it.
</details>

## 📝 Practice

```js
console.log("10" == 10);
console.log("10" === 10);
```
<details>
<summary>Answer</summary>

`true`, `false`. `==` converts `"10"` to `10`; `===` sees different types and returns false without converting.
</details>

```js
console.log(true == 1);
console.log(true == 2);
```
<details>
<summary>Answer</summary>

`true`, `false`. `true` always becomes `1`, so `1 == 2` is false. `==` doesn't do a truthy check.
</details>

```js
console.log(null == undefined);
console.log(null === undefined);
console.log(null == 0);
```
<details>
<summary>Answer</summary>

`true`, `false`, `false`. `null` is only loosely equal to `undefined` and is never converted to `0`.
</details>

```js
console.log(0 == "");
console.log("" == "0");
```
<details>
<summary>Answer</summary>

`true`, `false`. In the second, both are strings, so they're compared as text with no conversion.
</details>

```js
console.log([] == 0);
console.log([5] == 5);
console.log([1, 2] == 12);
```
<details>
<summary>Answer</summary>

`true`, `true`, `false`. `[1, 2] → "1,2" → NaN`, and NaN isn't equal to anything.
</details>

```js
const a = { name: "Ravi" };
const b = { name: "Ravi" };
const c = a;
console.log(a == b);
console.log(a === c);
```
<details>
<summary>Answer</summary>

`false`, `true`. `a` and `b` are different objects; `c` points to the same object as `a`.
</details>

```js
console.log([] == ![]);
```
<details>
<summary>Answer</summary>

`true`. `![]` → `false` → `[] == false` → `[] == 0` → `"" == 0` → `0 == 0`.
</details>

```js
console.log([] == "");
console.log([0] == false);
console.log(undefined == 0);
```
<details>
<summary>Answer</summary>

`true`, `true`, `false`. `[] → ""`; `false → 0`, `[0] → "0" → 0`; `undefined` is never converted in `==`.
</details>