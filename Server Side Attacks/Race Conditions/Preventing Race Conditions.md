# Preventing Race Conditions

Race conditions are fundamentally architecture and concurrency problems. They cannot be fixed by simply filtering user input (like XSS or SQLi).

**1. Implement Database Locks:**
As discussed, use Pessimistic or Optimistic locking on any database table that handles limits, balances, or critical state changes.

**2. Avoid State in Shared Memory:**
Web applications should be designed to be "stateless" whenever possible. If multiple requests don't need to share and modify the same variable in the server's RAM, they can't collide.

**3. Atomic Operations:**
Use database features that perform the check and the update in a single, indivisible step (an atomic operation).
Instead of:
1. `amount = SELECT balance FROM users`
2. `UPDATE users SET balance = amount - 100`

Use an atomic query:
`UPDATE users SET balance = balance - 100 WHERE balance >= 100`
The database engine guarantees that this single operation cannot be interrupted by another thread, completely eliminating the race condition.

**Where to Look (Golden Points):**
*   **The Final Word:** Finding race conditions requires understanding the underlying business logic of the application. The most devastating bugs are found when you ask yourself, "What would happen if the server processed step 1 of this feature, and step 3 of that feature, at the exact same time?"

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
