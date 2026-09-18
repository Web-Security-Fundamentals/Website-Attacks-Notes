# SQL vs. NoSQL

To hack a database, you have to understand how it speaks.

**Traditional SQL (Relational):**
Databases like MySQL or PostgreSQL use tables (like massive Excel spreadsheets) with strict columns and rows. 
They use a standard language called SQL to fetch data. 
Query: `SELECT * FROM users WHERE username = 'admin' AND password = 'password123'`
Hackers exploit this by injecting structural characters (like `'` or `OR 1=1`) to change the logic of the sentence.

**NoSQL (Non-Relational):**
Databases like MongoDB, CouchDB, or Redis don't use tables or standard SQL. They were built for modern, fast web apps. 
MongoDB, the most popular, stores data as JSON-like documents. 
Instead of writing a sentence, the application sends a JSON object to the database to ask for data.
Query: `db.users.find({ "username": "admin", "password": "password123" })`

Because they don't use the SQL language, traditional SQL Injection payloads (`' OR 1=1 --`) do absolutely nothing to a NoSQL database. You have to speak its specific language to hack it.

**Where to Look (Golden Points):**
*   **The Tech Stack:** Modern tech stacks (like the MEAN or MERN stack: MongoDB, Express, React, Node) almost exclusively use NoSQL. If you see an app built heavily on Node.js and JSON, assume it's running MongoDB.

<br>

# Prevention / Mitigation
*   **Avoid String Concatenation:** Just like SQL, never build NoSQL queries by concatenating user input directly into query strings (like JavaScript `where` clauses in MongoDB).
*   **Enforce Type Checking:** NoSQL databases often rely on JSON structure. Use strict schema validation (like Mongoose in Node.js) to ensure that if a field expects a string, it physically cannot accept an injected JSON object (like `{"$ne": ""}`).
*   **Disable JavaScript Execution:** If your database supports server-side JavaScript execution (like `$where` in MongoDB), disable it entirely in the configuration to prevent hackers from executing code directly inside the database engine.
