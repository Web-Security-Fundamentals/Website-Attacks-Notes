# Boolean-Based Blind SQL Injection

Boolean-based injection is like playing a game of "20 Questions" with the database when the website refuses to show you any errors or data.

You ask the database a question that is either True or False. Even though the website hides the database data, the web page will often look slightly different depending on the answer.

For example, on a news site:
You inject: "Show me article ID 5 AND is the first letter of the admin password an 'A'?"
*   If the page loads the article normally, the answer is **True**.
*   If the page says "Article Not Found" or is missing some text, the answer is **False**.

By automating this process, a hacker can slowly guess the entire password letter by letter, just by watching how the page reacts to True and False statements.

**Where to Look (Golden Points):**
*   **Pages that suppress errors:** If you type a single quote `'` and the page just redirects to the homepage or shows a custom "Oops" page instead of a database error, it's ripe for Boolean testing.
*   **Filtering & Sorting:** Look at parameters like `?sort_by=date` or `?filter=active`.
*   **Data Validation:** Endpoints that check if a username is taken during registration.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
