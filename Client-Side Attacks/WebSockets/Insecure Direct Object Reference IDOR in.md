# Insecure Direct Object Reference (IDOR) in WebSockets

Authorization flaws in WebSockets are incredibly common because developers mistakenly believe that the initial handshake provides permanent security.

**The Flaw (The One-Time Check):**
A developer requires a user to be logged in to initiate the WebSocket handshake. 
However, once the connection is open, the server stops checking who the user is. It assumes that any message arriving on that specific connection must be authorized.

**The Exploit (IDOR):**
1. The user logs in and opens a WebSocket to view their own private messages.
2. The browser sends a WebSocket message: `{"action": "fetch_messages", "user_id": 105}`
3. The hacker intercepts this message and changes it: `{"action": "fetch_messages", "user_id": 1}` (trying to view the Admin's messages).
4. Because the server assumes the open connection is already authenticated, it fails to check if User 105 is actually *allowed* to view User 1's messages. It obediently returns the Admin's private data over the socket.

**Where to Look (Golden Points):**
*   **The ID Hunt:** Just like standard REST APIs, look for any IDs, usernames, or role parameters inside the WebSocket message frames. Change them to refer to other users and see if the server leaks their data.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
