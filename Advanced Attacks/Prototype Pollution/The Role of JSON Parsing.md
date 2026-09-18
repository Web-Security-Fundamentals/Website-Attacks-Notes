# The Role of JSON Parsing

A crucial aspect of Prototype Pollution is understanding *how* the malicious payload gets into the JavaScript engine in the first place.

**Standard `JSON.parse()` is Safe:**
If a server receives a JSON string and uses the built-in `JSON.parse(userInput)` function, it creates a normal object. Even if the JSON string contains the key `__proto__`, the standard parser explicitly treats it as a normal, harmless string property attached to that specific object. It *does not* poison the global blueprint.

**The Danger Zone (Third-Party Parsers & Deep Merging):**
Prototype pollution almost always occurs during a secondary step:
1. The application parses the JSON safely.
2. The application takes that safe object and passes it to a third-party utility library (like `lodash.merge`, `extend`, or `deep-copy`) to merge it into a configuration file.
3. It is this *merge function* that iterates over the keys, sees the string `__proto__`, accesses the target object's `__proto__` property, and accidentally walks across the bridge into the global blueprint.

**Where to Look (Golden Points):**
*   **The Culprits:** The vulnerability rarely lies in the core application logic; it almost always lies in outdated third-party npm packages used for deep-cloning or deep-merging objects. If you know the application uses an older version of `lodash` or `hoek`, it is highly suspect.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
