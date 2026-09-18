# Database Locking (The Defense)

To fix a race condition, developers must ensure that only one thread can access and modify a piece of data at a time. The most robust way to do this is at the database level using "Locks."

**1. Pessimistic Locking:**
When Thread A wants to use the coupon code `WELCOME20`, it tells the database: "Lock this row."
Thread A checks if it's used, applies the discount, and marks it as used.
If Thread B arrives while Thread A is working, the database says, "Stop. This row is locked. Wait your turn." Thread B is forced to wait until Thread A finishes. When Thread B finally reads the row, it sees `hasBeenUsed = true` and fails safely.

**2. Optimistic Locking:**
Instead of locking the database (which slows down performance), the database uses a version number.
1. Thread A and Thread B both read the row simultaneously. `Version = 1`.
2. Thread A finishes first and tries to update the row. It says, "Update where Version = 1. Change Version to 2." Success.
3. Thread B finishes a microsecond later and tries to update the row. It says, "Update where Version = 1. Change Version to 2."
4. The database rejects Thread B because the Version is already 2! Thread B is forced to restart the entire process, reading the new, updated data.

**Where to Look (Golden Points):**
*   **As a Tester:** If you attempt a Single-Packet Attack on a coupon code and you receive one `HTTP 200 Success` and nineteen `HTTP 409 Conflict` or `HTTP 500` errors, it strongly indicates the developer has implemented Optimistic Locking or unique constraints in the database, successfully defending against the race.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
