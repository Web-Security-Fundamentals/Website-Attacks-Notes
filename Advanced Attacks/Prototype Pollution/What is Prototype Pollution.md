# What is Prototype Pollution?

Prototype Pollution is a vulnerability where a hacker exploits a flaw in the application's code to inject a malicious property directly into the global `Object.prototype` (the master blueprint).

**The Flaw (Recursive Merging):**
Developers frequently write functions to merge two JSON objects together, or to clone an object. A common operation is deep-merging user input into an existing configuration object.

Imagine a vulnerable merge function that blindly takes a key from the hacker's input and assigns it to the target object:
`target[key] = hackerInput[key]`

**The Exploit:**
In JavaScript, you can access an object's hidden prototype blueprint by typing the magical keyword `__proto__`.

The hacker sends a malicious JSON payload:
```json
{
  "name": "Alice",
  "__proto__": {
    "isAdmin": true
  }
}
```

The vulnerable merge function loops through the keys. It sees the key `__proto__`. Instead of treating it as a normal string, the JavaScript engine interprets it as a command to access the master blueprint!

The function executes: `target.__proto__.isAdmin = true`.

The hacker has successfully reached into the hidden master template and permanently etched `isAdmin: true` into it. 

**Where to Look (Golden Points):**
*   **The Entry Points:** Look for features that process complex, nested JSON objects. Features that update user profiles, process configuration files, parse URL query strings, or clone data are the most common places developers use vulnerable merge functions.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
