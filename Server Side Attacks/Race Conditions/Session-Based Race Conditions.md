# Session-Based Race Conditions

Race conditions don't always happen in the database; they frequently happen in the web server's memory, specifically regarding how it handles user sessions (cookies).

**The Flaw (Session Overwriting):**
Many web frameworks use file-based or memory-based session storage. When a request comes in, the server loads the user's session data into memory. When the request finishes, the server writes the data back to storage.

**The Exploit (The Password Change):**
Imagine a user is changing their password.
1. `POST /change-password` (Requires old password, sets new password in database).
2. The server updates the session to reflect the new state.

If the hacker has stolen a session cookie, but doesn't know the password, they can't normally take over the account if the victim changes their password (because the session should be invalidated).

However, if the hacker sends a massive flood of normal requests (e.g., `GET /profile`) at the exact same time the victim submits the `POST /change-password` request, a race condition occurs in the session handler.
The hacker's `GET` request loads the *old* session state into memory. The victim's request updates the password and saves the *new* session state. Then, the hacker's `GET` request finishes and overwrites the session storage with the *old* state again, accidentally keeping the hacker's stolen session alive even after a password change!

**Where to Look (Golden Points):**
*   **Session State:** Test race conditions on any endpoint that modifies the user's session state (login, logout, password change, role change). Spamming simultaneous requests during these transitions can often corrupt the session object, leading to bypasses.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
