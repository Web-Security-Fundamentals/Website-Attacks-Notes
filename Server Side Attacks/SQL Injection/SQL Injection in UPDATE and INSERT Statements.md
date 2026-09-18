# SQL Injection in UPDATE and INSERT Statements

Absolutely. While beginners usually hunt for SQL injection on search pages or login forms (which use `SELECT` statements to read data), injection can happen anywhere data is written or modified.

*   **INSERT Statements:** These are used to create new data (e.g., registering an account, leaving a comment, saving an audit log). If vulnerable, a hacker could inject data to create multiple admin accounts at once.
*   **UPDATE Statements:** These are used to modify existing data (e.g., editing your profile bio, changing a password). If vulnerable, a hacker could manipulate the query to update someone else's password instead of their own, or change their own privilege level from "user" to "admin".

These types of injections are often more dangerous because they directly alter the database, causing immediate and permanent damage.

**Where to Look (Golden Points):**
*   **Profile Settings:** Look at pages where you can edit your username, email, shipping address, or bio.
*   **Checkout Processes:** Updating cart quantities or applying discount codes.
*   **Registration Forms:** Especially fields that aren't strictly validated, like "Company Name" or "Job Title".

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
