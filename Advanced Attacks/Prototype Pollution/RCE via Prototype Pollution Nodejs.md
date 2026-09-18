# RCE via Prototype Pollution (Node.js)

On a backend Node.js server, Privilege Escalation is bad, but Remote Code Execution (RCE) is the ultimate goal. Hackers achieve this by polluting properties that Node.js internal libraries use to execute system commands.

**The Gadget (child_process):**
Node.js uses a built-in module called `child_process` (specifically functions like `spawn` or `exec`) to run operating system commands in the terminal.
These functions accept an "options" object where developers can define settings like environment variables.

`child_process.spawn("ls", [], options_object);`

**The Exploit:**
1. The hacker pollutes the global prototype with a malicious environment variable:
   `__proto__.env = { "NODE_OPTIONS": "--require /proc/self/environ" }`
2. Or they pollute the shell execution path:
   `__proto__.shell = "node"`
   `__proto__.env = { "EVIL": "console.log(require('child_process').execSync('cat /etc/passwd').toString())" }`

3. The hacker waits for the application to naturally execute *any* system command (even a safe one, like pinging a server).
4. When Node.js prepares to run the safe command, it checks the `options_object`. If the developer didn't explicitly define `env` or `shell`, Node.js pulls the hacker's malicious settings from the polluted prototype.
5. Node.js executes the command using the poisoned environment variables, triggering the hacker's payload and granting full RCE.

**Where to Look (Golden Points):**
*   **The RCE Chain:** Achieving RCE via Prototype Pollution requires two steps: 1) Find the vulnerable merge function to poison the prototype. 2) Trigger a "Gadget" (an internal Node.js function like `child_process.spawn` or `fork`) that relies on an undefined configuration object.

<br>

# Prevention / Mitigation
*   **Object.create(null):** When creating dictionaries or maps in JavaScript that will hold user data, use `Object.create(null)` instead of `{}`. This creates an object with no prototype, rendering it immune to pollution.
*   **Freeze the Prototype:** Use `Object.freeze(Object.prototype)` early in the application's lifecycle to completely lock down the global prototype object, preventing any properties from being added or modified.
*   **Use Safe Merge Functions:** Never write custom recursive merge functions. Use established, actively maintained libraries (like `lodash`) and ensure they are updated to versions patched against prototype pollution.
