# Second-Order SQL Injection

Second-order SQL injection is a sneaky attack that happens in two stages.

Most SQL injections are "first-order": you type the payload in, hit enter, and the attack happens immediately. 

In a "second-order" attack:
1.  **Stage 1 (The Trap):** You input a malicious payload (like `admin'--`). The application actually handles this safely and saves it to the database without triggering an attack. 
2.  **Stage 2 (The Trigger):** Later, you (or an admin) visit a completely different page on the website. The website reads your saved payload from the database and blindly trusts it, putting it into a new, insecure SQL query. The attack finally executes.

Because the payload sits dormant until someone triggers it, it often bypasses initial security scanners and firewalls.

**Where to Look (Golden Points):**
*   **Account Usernames:** Register an account with a malicious username. Then look for features that use your username, like "Password Reset", "Invoice Generation", or "Admin Dashboards".
*   **Profile Data:** Save a payload in your profile bio, then view your public profile page to see if it triggers an error.
*   **Shopping Carts:** Add an item to your cart with a modified, malicious name, then proceed to the checkout page where the cart is summarized.

<br>

# Prevention / Mitigation
*   **Use Parameterized Queries (Prepared Statements):** This is the ultimate defense. Parameterized queries force the database to treat user input purely as data, completely separating it from the SQL code structure.
*   **Use an ORM:** Object-Relational Mapping libraries (like Entity Framework or Sequelize) automatically use parameterized queries under the hood, significantly reducing the risk of manual injection.
*   **Principle of Least Privilege:** The database user account used by the web application should only have the minimum permissions necessary. It should not have root access or the ability to drop tables.
