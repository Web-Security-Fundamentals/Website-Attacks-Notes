# Why Scanners Miss Logic Flaws

Automated vulnerability scanners (like Nessus, Acunetix, or Burp Suite's active scanner) are incredibly good at finding technical flaws like SQL Injection or Cross-Site Scripting. 

They do this by throwing known bad characters (like `'` or `<script>`) at a website and watching to see if the website crashes or spits out an error. 

**However, scanners have no brain and no context.**

A scanner doesn't know that if you put a negative number in the "quantity" field of a shopping cart, the total price should not decrease your balance. It doesn't know that you shouldn't be able to apply the same 10% discount code 50 times in a row. It doesn't know that a user with the role "Student" shouldn't be able to edit the "Teacher's" grades.

To a scanner, an HTTP request that successfully updates a shopping cart with `-5` apples looks exactly like a perfectly normal, successful request. 

Finding business logic flaws requires human intuition. You have to understand what the application is *trying* to do, and then think of a scenario the developer didn't anticipate.

**Where to Look (Golden Points):**
*   **Trust Your Gut:** As a hacker, you have to read the documentation, use the app like a normal user, and ask yourself: "What happens if I do this out of order?" or "What happens if I give it data it logically shouldn't accept?"

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
