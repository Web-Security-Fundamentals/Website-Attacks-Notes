# Why Parameterized Queries Stop SQLi

To understand why parameterized queries work, you have to understand why SQL injection happens in the first place: the database gets confused between what is the *code* (the query) and what is the *data* (the user's input). 

When a developer glues user input directly into a SQL string, a malicious user can type SQL commands (like `OR 1=1`), and the database will execute them as code.

Parameterized queries (also called prepared statements) fix this by completely separating the code from the data. 

The developer sends the blueprint of the SQL query to the database first. The database compiles it and locks down the structure. Then, the user's input is sent separately and slotted into placeholders. Because the structure is already locked, even if the user types `OR 1=1`, the database treats it purely as text, not as a command.

**Where to Look (Golden Points):**
*   **Legacy Codebases:** Older PHP or ASP websites often use outdated database drivers that don't support prepared statements, relying heavily on insecure string concatenation.
*   **Complex Search Filters:** Sometimes developers use prepared statements for simple logins, but get lazy and use string concatenation for complex, dynamic search filters because it feels easier to code.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
