# Privilege Escalation via Prototype Pollution

Once a hacker has polluted the global prototype (the master blueprint), they rely on the application's code to make a mistake by assuming a property doesn't exist.

**The Scenario:**
The application has a function to check if a user is an administrator.
```javascript
let user = { username: "Bob" };

// Check if the user object explicitly has the isAdmin property
if (user.isAdmin === true) {
    grantAdminAccess();
}
```

**The Exploit:**
1. The developer wrote secure code. They created Bob, and Bob does not have the `isAdmin` property.
2. However, earlier, the hacker exploited a vulnerable merge function to pollute the prototype: `Object.prototype.isAdmin = true`.
3. When the code runs `if (user.isAdmin === true)`, the JavaScript engine looks at the `user` object. It doesn't see `isAdmin`.
4. The engine falls back to the master blueprint. "Ah, the prototype says `isAdmin` is true!"
5. The `if` statement evaluates to TRUE.
6. Bob is granted administrative access, even though he is just a regular user.

Because the master blueprint was poisoned, *every* user object in the entire application that doesn't explicitly have an `isAdmin` property defined will suddenly default to being an admin.

**Where to Look (Golden Points):**
*   **Undefined Checks:** Prototype pollution relies on the application looking for a property that is "undefined" and relying on the default. If the developer explicitly hardcoded `let user = { username: "Bob", isAdmin: false }`, the pollution fails, because the object has its own property and won't check the prototype.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
