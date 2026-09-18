# Cross-Site WebSocket Hijacking (CSWSH)

This is the WebSocket equivalent of a CSRF (Cross-Site Request Forgery) attack, but it is vastly more dangerous. 

In a normal CSRF, a hacker forces you to send a single, blind HTTP POST request. 
In a CSWSH attack, the hacker forces your browser to open a persistent, two-way connection, allowing them to constantly monitor your live data.

**The Flaw:**
When a browser initiates the HTTP Handshake to open a WebSocket, it automatically attaches your session cookies. 
However, WebSockets *do not* respect the Same-Origin Policy (SOP). A script on `evil.com` is perfectly allowed to ask for a WebSocket connection to `bank.com`.

If `bank.com` only relies on cookies to authenticate the handshake and doesn't check the `Origin` header, it will assume the connection is legitimate.

**The Exploit:**
1. You are logged into `bank.com`.
2. You visit `evil.com`.
3. The JavaScript on `evil.com` secretly initiates a WebSocket handshake to `ws://bank.com/live-transactions`.
4. Your browser automatically attaches your bank cookies to the handshake.
5. The bank sees the cookies, approves the connection, and starts streaming your live financial data over the WebSocket.
6. The JavaScript on `evil.com` reads this incoming stream and sends it to the hacker.

**Where to Look (Golden Points):**
*   **The Origin Header:** To test for CSWSH, intercept the initial HTTP Handshake request in Burp. Change the `Origin` header to `https://evil.com`. If the server responds with `101 Switching Protocols`, it is highly vulnerable to hijacking.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
