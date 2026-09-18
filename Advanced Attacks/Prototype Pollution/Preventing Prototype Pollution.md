# Preventing Prototype Pollution

Because this vulnerability targets a fundamental feature of the JavaScript language, preventing it requires a mix of good coding practices and defense-in-depth strategies.

**1. Object.create(null) (The Best Defense):**
When creating objects that will hold user input or configuration data, developers should use `let safeObject = Object.create(null);` instead of `let obj = {};`.
Objects created with `Object.create(null)` do **not** have a link to the global `Object.prototype`. They are completely isolated. Even if a vulnerable merge function tries to access `__proto__`, it doesn't exist, and the pollution fails.

**2. Freezing the Prototype:**
Developers can run `Object.freeze(Object.prototype)` at the very beginning of the application's startup. This locks the master blueprint, making it completely immutable. Any attempt to pollute it will be silently ignored or throw an error. (However, this can sometimes break older third-party libraries that rely on modifying the prototype).

**3. Validating and Filtering Keys:**
If using a recursive merge function, the developer MUST write strict logic to explicitly block dangerous keys.
```javascript
if (key === '__proto__' || key === 'constructor') {
    continue; // Skip this malicious key
}
```

**4. Update Dependencies:**
The vast majority of Prototype Pollution vulnerabilities exist in third-party utility libraries (`lodash`, `merge`, `defaults-deep`). Keeping `npm` packages updated to their latest, patched versions is critical.

**Where to Look (Golden Points):**
*   **As a Tester:** If you are auditing source code, run a search for recursive functions (functions that call themselves) that iterate over object keys using `for...in` loops without checking `hasOwnProperty()`. That is the textbook signature of a custom, vulnerable merge function.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
