# Error-based, Union-based, and Blind SQLi

Think of these as the three main strategies a hacker uses depending on how "chatty" the website is.

1.  **Error-based:** The website is very chatty. When you send a bad SQL command, the website crashes and shows the actual database error on the screen (like "Syntax error near..."). Hackers use these error messages to map out the entire database structure.
2.  **Union-based:** The website doesn't crash, but it proudly displays whatever the database returns. Hackers use the `UNION` command to glue their own malicious query onto the legitimate one. So, instead of returning "Shoes", the page returns "Admin Username: Password".
3.  **Blind SQLi:** The website gives absolutely nothing away. No errors, no weird data on the screen. The hacker has to ask the database "True or False" questions. Depending on whether the page loads normally or takes a long time to load, the hacker slowly pieces together the data letter by letter.

**Where to Look (Golden Points):**
*   **Error-based:** Look for sites that return messy, technical errors when you input a single quote `'` in a search bar or ID parameter.
*   **Union-based:** Look for pages that display lists of items, like product catalogs or article categories.
*   **Blind:** Look for login pages, tracking cookies, or sorting functions where the output doesn't change, but the backend still processes your input.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
