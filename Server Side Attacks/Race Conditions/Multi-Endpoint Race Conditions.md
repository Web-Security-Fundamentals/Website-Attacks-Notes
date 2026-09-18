# Multi-Endpoint Race Conditions

The most complex and dangerous race conditions occur not by spamming the same endpoint (like hitting "Apply Discount" 50 times), but by racing two *different* endpoints against each other.

**The Scenario (The Free Upgrade):**
A SaaS application has two endpoints:
1. `POST /cart/checkout` (Calculates the price based on your current cart and charges your credit card).
2. `POST /cart/add_item` (Adds an expensive item to your cart).

**The Exploit:**
The hacker's cart currently has one cheap item ($5). 
The hacker sets up their tool to send two requests at the exact same millisecond:
Request A: `POST /cart/checkout`
Request B: `POST /cart/add_item` (Adding a $1000 laptop).

**The Collision (The Race):**
1. Thread A (Checkout) reads the cart. The total is $5.
2. Thread B (Add Item) adds the $1000 laptop to the database.
3. Thread A (Checkout) proceeds to the payment gateway and charges the credit card for the amount it read in step 1 ($5).
4. Thread A completes the order, locking the cart.

Because Thread B snuck the laptop into the database *after* Thread A calculated the price, but *before* Thread A finalized the order, the hacker successfully purchases a $1000 laptop for $5.

**Where to Look (Golden Points):**
*   **State Transitions:** Look for multi-step processes (like Checkout, User Registration, or Document Approval). Try to change the state of the data (adding items, changing permissions) at the exact moment the final confirmation endpoint is processing.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
