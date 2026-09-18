# What is SQL Injection (SQLi)?

At its core, a website usually stores all its data (users, products, passwords) in a database. When you interact with the website, like logging in or searching, the website talks to the database using a language called SQL. 

SQL Injection happens when a hacker enters malicious SQL commands into a website's input fields (like a search bar or login form). If the website isn't built securely, it takes the hacker's input and runs it directly on the database. This allows the hacker to trick the database into giving up secrets it shouldn't, like other people's passwords, or even deleting data.

**Where to Look (Golden Points):**
*   **Search Bars:** Anywhere you can search for a product, article, or user.
*   **Login & Registration Forms:** Username and password fields.
*   **URL Parameters:** Look for things like `?id=5` or `?category=books`.
*   **Hidden Fields & Headers:** User-Agent, Referer, or cookies that might be logged to the database.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
