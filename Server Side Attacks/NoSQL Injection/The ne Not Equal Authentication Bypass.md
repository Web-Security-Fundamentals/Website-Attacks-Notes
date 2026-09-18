# The $ne (Not Equal) Authentication Bypass

As touched upon in Operator Injection, the `$ne` (Not Equal) operator is the "OR 1=1" of the NoSQL world. It is the easiest way to bypass login screens.

**The PHP Array Exploit:**
While APIs use JSON, traditional web forms send data as URL-encoded strings (e.g., `username=admin&password=test`). 

In PHP, a hacker can manipulate the HTML form input to force PHP to convert the input into an array, which translates perfectly into a MongoDB operator object.

The hacker changes the form submission from this:
`username=admin&password=test`

To this:
`username=admin&password[$ne]=test`

PHP parses this URL string and creates an array for the password:
`['username' => 'admin', 'password' => ['$ne' => 'test']]`

When the PHP MongoDB driver sends this to the database, it is perfectly formatted as a `$ne` operator query. The database asks: "Is the password not equal to 'test'?" Yes, it isn't. The hacker is logged in as admin.

**Where to Look (Golden Points):**
*   **Form Tampering:** If the site uses traditional forms (not JSON), intercept the request in Burp Suite and append `[$ne]` to the parameter names (e.g., `user[$ne]=x&pass[$ne]=y`). If the site is built on PHP and MongoDB, you will likely bypass the login.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
