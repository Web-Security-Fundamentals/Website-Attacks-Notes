# The Single-Packet Attack (SPA)

Historically, testing for race conditions was unreliable. If you sent 50 requests over the internet, network jitter (lag) meant they arrived at the server at slightly different times, ruining the synchronization required to trigger the bug.

**The Innovation (HTTP/2 SPA):**
Security researchers (specifically at PortSwigger) discovered a technique to guarantee perfect synchronization using the HTTP/2 protocol. This is called the Single-Packet Attack.

**How it works:**
In HTTP/2, you can send multiple requests over a single network connection using "streams."
Instead of sending 20 complete requests, the testing tool (like Burp Suite's Race Condition tool) does this:
1. It sends 99% of Request 1. It holds back the very last byte.
2. It sends 99% of Request 2. It holds back the last byte.
3. It does this for all 20 requests. 
4. The server is hanging, waiting for the final byte of all 20 requests to start processing them.
5. The tool bundles all 20 of the final bytes into a **single TCP packet** and fires it over the network.

When the server receives that single packet, it completes all 20 requests at the exact same microsecond. The server's processing threads all fire simultaneously, guaranteeing the race condition triggers if the vulnerability exists.

**Where to Look (Golden Points):**
*   **The Modern Method:** You no longer need to rely on luck or spamming thousands of requests to find race conditions. By using HTTP/2 Single-Packet Attacks (built into modern Burp Suite), you only need to send 10-20 requests to reliably prove a TOCTOU flaw.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
