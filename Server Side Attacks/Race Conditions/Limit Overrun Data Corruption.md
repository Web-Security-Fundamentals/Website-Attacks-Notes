# Limit Overrun (Data Corruption)

Limit overruns occur when a race condition allows a hacker to exceed a hardcoded physical or logical limit set by the application, often leading to data corruption or negative balances.

**The Flaw (Inventory System):**
An online store is selling a limited edition pair of shoes. The database says: `Stock = 1`.
The code logic:
1. `Check if (Stock > 0)`
2. `Process Payment`
3. `Stock = Stock - 1`

**The Exploit:**
Three different highly-motivated buyers (or a bot script) send a "Buy Now" request at the exact same millisecond.

*   Thread A checks: Stock is 1. (Proceeds)
*   Thread B checks: Stock is 1. (Proceeds)
*   Thread C checks: Stock is 1. (Proceeds)

All three threads process the payment. 
Then they all update the database. 
The database subtracts 1 three times. The inventory now shows `Stock = -2`.

The company has successfully sold 3 pairs of shoes, but only physically possesses 1 pair. They now have angry customers and a corrupted database.

**Where to Look (Golden Points):**
*   **Scarcity Mechanics:** Look for features with hard limits: "Only 5 seats left," "Maximum 3 uploads per user," or "Transfer up to $500 daily." Attempting to exceed these limits using parallel, high-speed requests is the core of Limit Overrun testing.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
