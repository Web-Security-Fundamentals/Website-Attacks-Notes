# Race Conditions in Business Logic

A race condition happens when a website tries to do two things at the exact same time, and the logical rules trip over each other. 

It exploits the tiny fraction of a second between when a server *checks* a rule, and when it *updates* the database.

**The Flawed Logic (Discount Codes):**
Imagine you have a single-use coupon code: `50_OFF`.
When you submit it, the server logic is:
1. Check database: Has this code been used? (Yes/No)
2. If No, apply 50% discount to cart.
3. Update database: Mark code as "Used".

**The Exploit:**
A hacker uses a tool to send 10 identical requests applying the discount code at the *exact same millisecond*.

Because servers handle requests in parallel (using multiple threads), all 10 threads hit Step 1 simultaneously.
Thread 1: Has code been used? No.
Thread 2: Has code been used? No.
...
Thread 10: Has code been used? No.

All 10 threads pass the security check before *any* of them reach Step 3 to mark it as used. All 10 threads apply the 50% discount. The hacker's cart is now discounted by 500%, resulting in a massive negative balance.

**Where to Look (Golden Points):**
*   **Financial Transactions:** Transferring money between accounts (send $10 to a friend 100 times simultaneously when you only have $10 in your account).
*   **Limits & Quotas:** Bypassing limits on API usage, voting in polls, or redeeming limited-edition items.
*   **Tools:** Use Burp Suite Intruder or specialized tools like Turbo Intruder to send requests with zero delay to test for race conditions.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
