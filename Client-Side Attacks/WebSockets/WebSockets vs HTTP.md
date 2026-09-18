# WebSockets vs. HTTP

To hack WebSockets, you must understand how they change the fundamental rules of web traffic.

**Traditional HTTP (The Walkie-Talkie):**
HTTP is a half-duplex, request-response protocol. 
1. The browser says: "Give me the homepage" (Request).
2. The server responds: "Here it is" (Response).
3. The connection is closed. The server *cannot* speak to the browser again unless the browser asks another question.

**WebSockets (The Telephone Call):**
WebSockets (`ws://` or `wss://`) provide a full-duplex, persistent connection.
1. The browser says: "Let's open a WebSocket."
2. The server agrees. The connection stays wide open.
3. Now, the browser can send messages to the server at any time, AND the server can push messages to the browser at any time, without waiting for a request.

This is essential for real-time applications like live chat, multiplayer games, and stock market tickers.

**Where to Look (Golden Points):**
*   **Burp Suite History:** WebSocket traffic does not appear in the normal HTTP Proxy history in Burp Suite. You have to click the dedicated "WebSockets history" tab. If a site feels "real-time" but you don't see constant HTTP requests, they are definitely using WebSockets.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
