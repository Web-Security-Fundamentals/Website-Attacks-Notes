# Extracting Lengths with $where

When performing Blind Injection, a hacker needs to know how long the secret data is before they start guessing it character by character. 

Using the `$where` operator and JavaScript execution, this becomes trivial.

**The Exploit:**
The hacker wants to know the exact length of the administrator's password. They inject a JavaScript payload that checks the length and triggers a time delay if it's correct.

Payload: 
`' || (this.password.length == 10 && sleep(5000)) || '1'=='2`

**How it works:**
1. The database checks the first document.
2. It executes the JavaScript: "Is the password length exactly 10?"
3. If it is 10, the statement is true, so it moves to the next part of the `&&` (AND) statement, executing the `sleep(5000)`. The server hangs for 5 seconds.
4. If it is NOT 10, the statement is false, it skips the sleep command, and responds instantly.

The hacker writes a script to try lengths 1, 2, 3... until the server hangs. They now know exactly how many characters they need to extract.

**Where to Look (Golden Points):**
*   **The Power of 'this':** In a MongoDB `$where` clause, the keyword `this` refers to the current document (database row) being processed. Hackers use `this.[fieldname]` to access and evaluate any hidden data in the database, even if they don't know the exact value.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
