# SQL Injection to Remote Code Execution (RCE)

Most of the time, SQL injection is used to steal or delete data. But if the database is configured poorly, a hacker can use SQLi to completely take over the underlying server. This is called Remote Code Execution (RCE).

Depending on the database type, the hacker can send SQL commands that interact with the computer's operating system:
*   **In Microsoft SQL Server:** There is a feature called `xp_cmdshell` that literally lets you run Windows command prompt commands directly from a SQL query. 
*   **In MySQL:** You can use the `INTO OUTFILE` command. This tells the database to take the results of a query and save it as a file on the server's hard drive. A hacker can write a malicious script and save it directly into the website's public folder, allowing them to control the site.

**Where to Look (Golden Points):**
*   **Highly Privileged Connections:** This usually only works if the web application connects to the database as an administrator (like 'sa' or 'root').
*   **Older Infrastructure:** Legacy systems often leave features like `xp_cmdshell` enabled by default.
*   **File Upload Areas:** If you can inject SQL, try to write a file to a directory where images or attachments are usually stored, as these are often publicly accessible.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
