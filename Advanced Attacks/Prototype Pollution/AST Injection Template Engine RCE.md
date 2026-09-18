# AST Injection (Template Engine RCE)

This is one of the most common ways hackers turn Prototype Pollution into Remote Code Execution on Node.js web servers. It targets Template Engines (like Pug, EJS, or Handlebars).

**The Concept:**
Template engines take HTML templates and inject dynamic variables into them before sending the page to the user. To do this quickly, they compile the HTML into a massive, complex object called an Abstract Syntax Tree (AST).

**The Flaw:**
During the compilation process, the template engine looks at various configuration options to decide how to compile the code. If a configuration option is missing, it falls back to the global prototype.

**The Exploit:**
1. The hacker pollutes the prototype with a specific property used by the template engine compiler. For the popular `Pug` engine, the gadget is often a property called `line`.
   Payload: `{"__proto__": {"line": "console.log(require('child_process').execSync('id').toString())"}}`
2. The hacker visits any page on the website that uses the Pug template engine.
3. The server starts compiling the HTML template. It checks the options for a `line` property, doesn't find one, and pulls the hacker's malicious string from the poisoned prototype.
4. The compiler injects the hacker's string directly into the compiled JavaScript code.
5. The server executes the compiled code, triggering the OS command and giving the hacker full RCE.

**Where to Look (Golden Points):**
*   **Template Identification:** If you find a Prototype Pollution vulnerability, immediately try to identify the backend template engine (look at file extensions like `.ejs`, `.pug`, `.hbs` in error messages or source code). Security researchers have published specific prototype pollution "Gadget payloads" for almost every major template engine.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
