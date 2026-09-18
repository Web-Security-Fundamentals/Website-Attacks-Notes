# Best Practices for Securing WebSockets

Securing WebSockets requires applying traditional HTTP security concepts to a persistent, binary stream.

**1. Authenticate the Handshake (and the Messages):**
Never allow unauthenticated users to open sensitive WebSockets. Validate the user's session cookies during the HTTP Handshake. Furthermore, for highly sensitive actions, require the client to send a secure Authentication Token (like a JWT) inside the very first WebSocket message frame before processing any data.

**2. Protect against CSWSH (Check the Origin):**
The server must strictly validate the `Origin` header during the HTTP Handshake. If the Origin is not explicitly whitelisted (e.g., `https://mybank.com`), the server must reject the 101 Switching Protocols response.

**3. Implement Anti-CSRF Tokens:**
Just like traditional forms, the initial WebSocket handshake should require a random, unpredictable CSRF token passed in the URL or headers to guarantee the request was initiated intentionally by the user.

**4. Treat Messages as Untrusted Input:**
Never assume data arriving over a WebSocket is safe just because the connection is open. Every single incoming JSON message must be validated, sanitized for XSS/SQLi, and strictly authorized to ensure the user has permission to perform that specific action.

**Where to Look (Golden Points):**
*   **As a Tester:** Your testing strategy should be two-fold: First, attack the HTTP Handshake (try CSWSH, Origin spoofing, dropping auth headers). Second, if the connection opens, attack the data stream (fuzz the JSON structure, try IDOR, inject XSS).

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
