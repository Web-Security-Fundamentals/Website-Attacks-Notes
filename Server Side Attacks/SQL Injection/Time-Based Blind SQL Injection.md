# Time-Based Blind SQL Injection

Time-based blind SQLi is used when the website is completely locked down. It shows no errors, and the page looks exactly the same whether you inject a True statement or a False statement. 

To figure out if their injection is working, a hacker forces the database to "sleep" (pause) before sending a response. 

The hacker asks: "Is the first letter of the admin password an 'A'? If it is, go to sleep for 10 seconds."
*   If the website takes exactly 10 seconds to load, the hacker knows the letter is 'A'.
*   If the website loads instantly, the letter is not 'A'.

It's a slow process, but it allows hackers to extract data from seemingly impenetrable websites.

**Where to Look (Golden Points):**
*   **Analytics and Tracking:** Look at HTTP headers like `User-Agent`, `Referer`, or custom tracking cookies. These are often logged silently to a database without changing anything on the webpage.
*   **Logins & Forms:** Any form submission where the response is always a generic "Thanks!" regardless of what you input.
*   **Background Jobs:** Features like sending emails or generating reports where the input is processed asynchronously.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
