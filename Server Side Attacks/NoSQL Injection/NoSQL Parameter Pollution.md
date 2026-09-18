# NoSQL Parameter Pollution

Parameter Pollution occurs when a hacker sends multiple parameters with the exact same name in a single web request. How the backend server handles the duplicates can lead to vulnerabilities.

**The Flaw (Node.js/Express):**
If you send a request like: `?username=admin&username=test`
Different frameworks handle this differently. 
Node.js (using the Express framework) does something unique: it takes both values and combines them into an array.
The backend receives: `username: ["admin", "test"]`

**The Exploit:**
If the backend takes this array and blindly passes it into a MongoDB query, it can cause unexpected behavior. 

For example, if the application has a rule: "Only allow access if username == 'guest'".
The hacker sends: `?username=guest&username=admin`
The security check might only look at the first item in the array (`guest`) and approve the request. 
However, when the array `["guest", "admin"]` is passed to MongoDB, the database might process it using an implicit `$in` operator, returning the data for the 'admin' account instead of the 'guest' account.

**Where to Look (Golden Points):**
*   **Duplicate Parameters:** Always try duplicating parameters in the URL query string and the body of POST requests. If you get a 500 Internal Server Error, it strongly indicates the backend combined them into an array and the database rejected the unexpected data type, proving it's vulnerable to pollution.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
