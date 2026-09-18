# What is a Race Condition?

A Race Condition (also known as a Time-of-Check to Time-of-Use or TOCTOU flaw) occurs when a system relies on a specific sequence of events happening one after the other, but a hacker forces those events to happen simultaneously, causing the logic to break.

**The Real World Example:**
Imagine you have $100 in your bank account. You go to two different ATMs at the exact same time with a friend. 
1. You both press "Withdraw $100" at the exact same millisecond.
2. ATM 1 checks your balance: "He has $100. Approved."
3. ATM 2 checks your balance a microsecond later: "He has $100. Approved."
4. ATM 1 dispenses $100 and updates your balance to $0.
5. ATM 2 dispenses $100 and updates your balance to $0.

You started with $100, but you walked away with $200 because the system couldn't process the two actions fast enough to realize the money was gone before the second action completed.

**The Web Equivalent:**
Web servers handle thousands of requests simultaneously using "threads". If a developer writes code that checks a condition (Time-of-Check) and then performs an action (Time-of-Use), but fails to "lock" the data in between, a hacker can send multiple HTTP requests at the exact same millisecond to cause a collision and bypass the rules.

**Where to Look (Golden Points):**
*   **Limits and Boundaries:** Race conditions are most commonly found in features that enforce limits: withdrawing money, applying discount codes, voting in a poll, redeeming a gift card, or transferring points.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
