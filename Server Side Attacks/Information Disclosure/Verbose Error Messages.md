# Verbose Error Messages

When a web application encounters a problem (like a database connection failure or a bad line of code), it panics. 

In a development environment, it is incredibly helpful for the server to spit out a massive, detailed error page (a "stack trace") so the programmer can fix the bug. 

**The Flaw:**
The vulnerability occurs when developers push the website to the live, public production server but forget to turn off "Debug Mode."

**The Exploit:**
A hacker intentionally tries to break the application. They put a single quote (`'`) in a search box, or type letters where a number is expected in the URL (`site.com/user?id=apple`).

Instead of a friendly "Oops, something went wrong" page, the server vomits a raw stack trace.
*   The hacker sees: `java.sql.SQLException: Syntax error in SQL statement SELECT * FROM users WHERE id='apple'`.
*   The hacker now knows the exact database type (Java SQL), the table name (`users`), the column name (`id`), and confirmation that the input is vulnerable to SQL injection.

**Where to Look (Golden Points):**
*   **Fuzzing for Errors:** Never just use a website normally. Send massive paragraphs of text into name fields, send negative numbers, change HTTP methods from GET to POST. Try to force the server into a state it didn't anticipate, and read the resulting errors.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
