# NoSQL Operator Injection

This is the most common and devastating form of NoSQL Injection. It does not rely on breaking syntax with quotes; it relies on abusing MongoDB's built-in query operators.

MongoDB uses special JSON keys starting with a dollar sign (`$`) to perform logical checks.
*   `$ne`: Not Equal
*   `$gt`: Greater Than
*   `$in`: In array
*   `$regex`: Regular Expression

**The Flaw:**
The developer expects the user to send a standard string for a login:
`{"username": "admin", "password": "SecretPassword"}`

The backend takes that JSON and passes it directly to MongoDB:
`db.users.find({ username: req.body.username, password: req.body.password })`

**The Exploit:**
Because the backend expects JSON, the hacker uses a proxy to intercept the request and changes the `password` field from a simple string into a MongoDB Operator object:

`{"username": "admin", "password": {"$ne": "WrongPassword"}}`

The backend blindly passes this object to MongoDB. 
The database reads the query: "Find a user where the username is 'admin', AND the password is NOT EQUAL TO 'WrongPassword'."

Since the real admin password is not "WrongPassword," the statement is mathematically true! The database returns the admin record, bypassing the authentication check completely without knowing the actual password.

**Where to Look (Golden Points):**
*   **JSON Endpoints:** This attack only works if the server is taking your input and parsing it as a JSON object or array. Look for APIs that accept `Content-Type: application/json`. Intercept the request and replace simple string values (like `"password": "test"`) with operator objects (`"password": {"$ne": ""}`).

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
