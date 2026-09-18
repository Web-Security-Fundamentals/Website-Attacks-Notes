# NoSQL Syntax Injection

In older MongoDB setups, or in setups where developers are trying to do complex operations, the server might use a function like `$where` or execute raw JavaScript on the database server to evaluate a query.

This is highly dangerous because it allows the hacker to break out of the intended logic string, very similar to traditional SQL Injection.

**The Flaw:**
The developer writes code that stitches user input into a JavaScript string evaluated by MongoDB:
`db.users.find({ $where: "this.username == '" + userInput + "'" })`

**The Exploit:**
The hacker injects a payload with a single quote and a JavaScript boolean bypass:
Payload: `admin' || '1'=='1`

The server stitches it together and executes:
`db.users.find({ $where: "this.username == 'admin' || '1'=='1'" })`

Because `'1'=='1'` is always mathematically true, the database ignores the username check, returns every user in the database, and likely logs the hacker into the first account it finds (usually the Admin).

**Where to Look (Golden Points):**
*   **The Classic Probes:** Even though it's NoSQL, your first step should still be testing classic syntax breakers like `'`, `"`, `\`, and `;`. If the server returns a massive error containing words like `SyntaxError` or `Unexpected identifier`, you have found a syntax-based injection point.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
