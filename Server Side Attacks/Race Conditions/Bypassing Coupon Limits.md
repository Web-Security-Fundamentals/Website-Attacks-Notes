# Bypassing Coupon Limits

This is the most classic and easy-to-understand Race Condition on e-commerce websites.

**The Flaw:**
A store gives you a one-time use coupon code: `WELCOME20`.
The backend logic looks like this:
1. `if (coupon.hasBeenUsed == false)`  *(The Check)*
2. `applyDiscountToCart()`
3. `coupon.hasBeenUsed = true`         *(The Use/Update)*

**The Exploit:**
If you send one request, it works normally.
But a hacker uses a tool like Burp Suite or Turbo Intruder to send **50 identical requests** to apply the coupon, perfectly synchronized to hit the server at the exact same millisecond.

Because the server is multi-threaded, 10 different processing threads pick up the requests at the same time.
*   Thread 1 checks: Has it been used? No.
*   Thread 2 checks: Has it been used? No.
*   ...
*   Thread 10 checks: Has it been used? No.

All 10 threads pass the security check before *any* of them have a chance to reach step 3 and update the database to mark it as used. 
All 10 threads apply the 20% discount. The hacker gets 200% off their order and the store owes them money.

**Where to Look (Golden Points):**
*   **The Turbo Intruder:** To test for race conditions, standard Burp Repeater isn't fast enough. You must use a tool designed to send packets simultaneously across multiple connections to ensure they hit the server's processing threads at the exact same moment.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
