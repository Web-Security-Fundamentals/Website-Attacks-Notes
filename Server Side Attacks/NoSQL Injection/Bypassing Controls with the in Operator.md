# Bypassing Controls with the $in Operator

The `$in` operator in MongoDB is used to check if a value exists within an array of possibilities (like saying, "Find users whose role is in this list: [Admin, Manager]").

Hackers abuse it to expand the scope of a query, forcing the database to return data they aren't authorized to see.

**The Flaw:**
An API endpoint allows you to view your own profile:
`GET /api/user?id=123`

The backend query looks like:
`db.users.find({ id: req.query.id })`

**The Exploit:**
The hacker intercepts the request and changes the `id` parameter from a string into an `$in` operator array:
`GET /api/user?id[$in][]=123&id[$in][]=1&id[$in][]=2`

The backend Node/PHP server parses this complex URL structure into a JSON object:
`id: { $in: [123, 1, 2] }`

It passes this directly to MongoDB. The database obediently returns the profile for the hacker (123), but also returns the profiles for the Admin (1) and Manager (2), completely bypassing the access control logic.

**Where to Look (Golden Points):**
*   **Array Injection:** In URL query strings, appending `[]` or `[$in][]` to a parameter name forces many backend frameworks to parse the input as an array. Use this on ID parameters, search fields, or status filters to force the database to return records you aren't supposed to see.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
