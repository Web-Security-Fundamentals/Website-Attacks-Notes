# Unauthenticated WebSockets (Information Leaks)

Sometimes developers use WebSockets for public, broadcast data—like a live ticker showing the current price of Bitcoin. Because this data is public, they don't require any authentication during the HTTP Handshake.

**The Flaw (Over-Broadcasting):**
The vulnerability occurs when developers use the *same* WebSocket endpoint to broadcast both public and private data, relying on the client-side JavaScript to filter out what the user shouldn't see.

**The Exploit:**
1. A hacker connects an automated script to the public `ws://exchange.com/live-feed`.
2. The server constantly pumps data down the socket.
3. The hacker watches the raw feed. Mixed in with the public Bitcoin prices, they suddenly see a message:
   `{"type": "trade_execution", "user": "alice@gmail.com", "amount": 50000}`
4. The frontend website was programmed to ignore these messages, but because the hacker is connected directly to the raw socket, they capture a massive stream of confidential data meant for other users.

**Where to Look (Golden Points):**
*   **The Firehose:** Never rely on the web application UI when testing WebSockets. Connect directly to the endpoint using a script (like Python's `websocket-client`) or Burp Suite, let it run for an hour, and search the raw output for sensitive keywords like `password`, `email`, `token`, or `admin`.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
