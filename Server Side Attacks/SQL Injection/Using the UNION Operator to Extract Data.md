# Using the UNION Operator to Extract Data

In SQL, `UNION` is a handy command that takes the results of two separate searches and stitches them together into one single list. 

Hackers abuse this by taking a normal website search, and attaching their own secret search to the end of it. 

Imagine a store showing products: `SELECT name, price FROM items WHERE category='toys'`
The hacker inputs a payload so the query becomes:
`SELECT name, price FROM items WHERE category='toys' UNION SELECT username, password FROM users`

Now, the website will display a list of toys on the screen, but right below the toys, it will list all the usernames and passwords from the database, treating them as if they were product names and prices!

**Where to Look (Golden Points):**
*   **Product Listings & Search Results:** Anywhere the website fetches data and displays it in a table, grid, or list format.
*   **User Profiles:** If a URL has `?user_id=10`, try injecting a UNION payload to see if you can pull data from a completely different table into the profile view.
*   The key is finding an endpoint that actively reflects database content back onto your screen.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
