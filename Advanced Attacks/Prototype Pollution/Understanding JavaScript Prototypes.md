# Understanding JavaScript Prototypes

To understand Prototype Pollution, you must first understand a fundamental quirk of the JavaScript programming language.

Unlike Java or C++ which use rigid "Classes" to build objects, JavaScript uses a concept called "Prototypes".

**The Concept:**
When you create a simple object in JavaScript, like a user profile:
`let user = { name: "Alice", role: "guest" };`

You might think that object only has two properties. But if you type `user.toString()`, it works! Where did the `toString()` function come from? It's not in the object you wrote.

**The Hidden Prototype:**
In JavaScript, almost every object is secretly linked to a master template called the `Object.prototype`. 
When you ask an object for a property it doesn't have (like `user.isAdmin`), the JavaScript engine says, "I don't see it here. Let me check your hidden Prototype template." If the template has it, the engine uses that.

**The Golden Rule of JS:**
The `Object.prototype` is the master blueprint shared by **every single object** in the entire application. If you change the master blueprint, you instantly change the behavior of every object that exists now, and every object that will be created in the future.

**Where to Look (Golden Points):**
*   **The Target:** Prototype Pollution is almost exclusively a vulnerability found in JavaScript environments (Node.js on the backend, or standard JS in the browser). You will not find this vulnerability in PHP, Python, or Java.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
