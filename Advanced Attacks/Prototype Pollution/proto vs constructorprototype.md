# __proto__ vs. constructor.prototype

When hackers try to exploit Prototype Pollution, the most famous payload is `__proto__`. However, modern security filters often block this exact word. Hackers must use an alternative path to reach the master blueprint.

**The Front Door (`__proto__`):**
`__proto__` is a magical getter/setter property built into objects that provides a direct, easy bridge to the prototype.
Payload: `{"__proto__": {"isAdmin": true}}`

**The Back Door (`constructor.prototype`):**
If a Web Application Firewall (WAF) or a code filter simply blocks any JSON key named `__proto__`, the hacker uses the back door.
In JavaScript, every object has a property called `constructor` (which points to the function that created it, usually the global `Object` function). That constructor function has a property called `prototype`, which is the exact same master blueprint!

Payload: 
```json
{
  "constructor": {
    "prototype": {
      "isAdmin": true
    }
  }
}
```

By nesting the payload, the hacker walks around the `__proto__` filter, accesses the constructor, steps into its prototype, and poisons the blueprint anyway.

**Where to Look (Golden Points):**
*   **Bypass the Filter:** Never stop testing just because `__proto__` is filtered. Always immediately test the `constructor.prototype` payload. If the backend is using a recursive merge function, it will follow the nested JSON right to the master template.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
