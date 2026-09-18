# Escaping vs. Parameterized Queries

Before parameterized queries became the standard, developers tried to stop SQL injection by "escaping" or "sanitizing" user input. 

Escaping means looking at the user's input and trying to neutralize dangerous characters. For example, if a user types a single quote `'`, the code automatically changes it to `'` so it doesn't break the SQL query.

This sounds good in theory, but it's fundamentally flawed for beginners:
1.  **It's easy to forget:** A developer has to remember to manually escape every single piece of input, on every single page. Forgetting just once compromises the whole site.
2.  **Context matters:** Escaping works differently depending on where the data is going (inside quotes, outside quotes, etc.).
3.  **Hackers are clever:** Over the years, hackers have found incredibly complex ways to bypass escaping functions using weird character sets or encodings.

Parameterized queries are superior because they don't try to "clean" the bad data; they just change how the database handles it, making the bad data entirely harmless by default.

**Where to Look (Golden Points):**
*   **Custom Filtering:** If a website boasts about having a "custom WAF" or input filtering, they are likely trying to sanitize input rather than using prepared statements. Try using URL encoding, double encoding, or alternative characters to bypass their filters.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
