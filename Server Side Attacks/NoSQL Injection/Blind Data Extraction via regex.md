# Blind Data Extraction via $regex

If a NoSQL injection vulnerability exists, but the application doesn't return the data to the screen (like a login form that just says "Success" or "Fail"), you have a Blind Injection scenario.

Hackers use the `$regex` (Regular Expression) operator to ask the database yes/no questions and slowly extract passwords character by character.

**The Exploit (Extracting a Password):**
The hacker wants to steal the admin's password token. They intercept a login request and use the `$regex` operator to ask the database: "Does the admin's password start with the letter 'a'?"

Payload: `{"username": "admin", "password": {"$regex": "^a"}}`

*   If the server responds "Login Failed," the hacker knows the password does NOT start with 'a'.
*   They try 'b': `{"$regex": "^b"}`. Failed.
*   They try 'c': `{"$regex": "^c"}`. Success! (The server logged them in or gave a different response).
*   Now they know the first letter is 'c'. They move to the next letter: `{"$regex": "^ca"}`, then `{"$regex": "^cb"}`, etc.

By automating this with a script, a hacker can extract a 30-character secret token in a matter of seconds, without the database ever explicitly printing the token to the screen.

**Where to Look (Golden Points):**
*   **Boolean Differences:** Look for any endpoint that gives a different response based on a true/false condition (e.g., "Username available" vs "Username taken", or HTTP 200 vs HTTP 401). Use the `$regex` operator in your JSON payloads to ask true/false questions about other hidden fields in the database.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
