# Security Bypass via Race Conditions

Race conditions don't just steal money or items; they can be used to bypass critical security checks, such as multi-factor authentication (MFA) or CAPTCHAs.

**The Flaw (MFA Implementation):**
Imagine a poorly implemented MFA system:
1. User enters Username/Password.
2. Server generates a random 6-digit code, emails it, and temporarily saves it in the database: `CurrentCode = 123456`.
3. The user has 3 attempts to guess it before the account locks.
   `if (FailedAttempts >= 3) { LockAccount() }`

**The Exploit:**
The hacker doesn't know the code. But they know they have 3 tries.
They use an automated tool to send **100 guesses simultaneously** (e.g., trying codes 000000 through 000099).

Because the requests hit the server at the exact same time, all 100 processing threads check the database:
`if (FailedAttempts >= 3)`
Since no thread has failed *yet*, the database says `FailedAttempts = 0`. All 100 threads are allowed to proceed and check their guess against the real code. 

The hacker bypassed the 3-attempt limit, allowing them to brute-force the MFA code before the server has time to lock the account.

**Where to Look (Golden Points):**
*   **Rate Limits and Lockouts:** Any security feature that relies on counting (e.g., "Block IP after 5 bad passwords") is a prime target for a race condition. By sending requests faster than the server can count, you can bypass the block.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
