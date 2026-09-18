# Preventing NoSQL Injection

Preventing NoSQL injection requires stopping the user from controlling the *structure* of the database query.

**1. Avoid Dangerous Operators (Disable $where):**
The `$where` operator (which executes raw JavaScript) is incredibly dangerous and is almost never required for modern applications. It should be explicitly disabled in the MongoDB server configuration.

**2. Strict Type Checking (The Best Defense):**
Because Operator Injection relies on the hacker turning a simple string (like a password) into an object (like `{"$ne": "test"}`), the application must strictly enforce data types.
Before the backend passes data to MongoDB, it must check: "Is `req.body.password` a String?"
If it is an Object or an Array, the application must instantly reject the request. If it's strictly a String, the `$ne` operator is treated as literal text (a password containing a dollar sign) and fails harmlessly.

**3. Use Object Data Modeling (ODM) Libraries:**
Developers should use libraries like **Mongoose** (for Node.js). 
Mongoose forces developers to define a strict "Schema" (a blueprint) for their data. If the schema dictates that `password` must be a String, Mongoose will automatically reject or sanitize any attempt to pass an operator object into that field, neutralizing the injection attack automatically.

**Where to Look (Golden Points):**
*   **As a Tester:** If you try sending an operator like `{"$ne": ""}` and the server responds with a 400 Bad Request error stating "Expected String, received Object," the developer has implemented strict type checking and the injection path is closed.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
