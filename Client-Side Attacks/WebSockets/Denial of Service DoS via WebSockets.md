# Denial of Service (DoS) via WebSockets

Because WebSockets are persistent, they consume significantly more server memory and resources than a quick HTTP request. A server can only hold a limited number of connections open simultaneously.

**The Exploit (Connection Exhaustion):**
1. The hacker writes a simple script that repeatedly initiates WebSocket handshakes with the target server.
2. The script opens a connection, but never closes it.
3. The script does this 10,000 times a second.
4. The server quickly reaches its maximum limit for open TCP connections (e.g., 65,535 connections).
5. When a legitimate user tries to access the website, the server refuses the connection because its network ports are completely exhausted.

**The Exploit (Processing Exhaustion):**
Even if the server limits connections, a hacker can open a single connection and spam it with massive, complex JSON payloads as fast as possible. Because the server is trying to parse and process every incoming message in real-time, it maxes out its CPU.

**Where to Look (Golden Points):**
*   **Rate Limiting:** WebSockets must have strict rate limits on both the number of connections per IP address AND the number of messages processed per second on a single connection. If you can send 1,000 messages a second without getting disconnected, the server is vulnerable to DoS.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
