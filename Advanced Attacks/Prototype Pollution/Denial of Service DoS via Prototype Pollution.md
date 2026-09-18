# Denial of Service (DoS) via Prototype Pollution

While Privilege Escalation and RCE are complex and require the application to use specific "Gadgets," causing a Denial of Service (crashing the server) via Prototype Pollution is incredibly easy and almost guaranteed if the vulnerability exists.

**The Flaw:**
The JavaScript `Object.prototype` contains many default, built-in functions that the entire application relies on to function correctly (e.g., `toString`, `valueOf`, `hasOwnProperty`).

**The Exploit:**
The hacker pollutes the prototype, but instead of adding a new property like `isAdmin`, they *overwrite* a critical built-in function with garbage data (like a string).

Payload:
```json
{
  "__proto__": {
    "toString": "Hacked!"
  }
}
```

**The Impact:**
1. The global blueprint is poisoned. The master `toString` function is destroyed and replaced with the string "Hacked!".
2. Seconds later, deep in the backend Node.js code, a completely unrelated logging function tries to print an object to the console by calling `someObject.toString()`.
3. The JavaScript engine looks for `toString`, finds the string "Hacked!", and tries to execute it as a function.
4. The engine throws a catastrophic `TypeError: someObject.toString is not a function`.
5. The entire Node.js server crashes and goes offline for every user.

**Where to Look (Golden Points):**
*   **Testing Caution:** **NEVER test this on a live production server.** Overwriting built-in functions will instantly crash the application, and because the prototype is global, the server might remain in a broken state until it is completely restarted by an administrator.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
