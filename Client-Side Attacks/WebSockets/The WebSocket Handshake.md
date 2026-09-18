# The WebSocket Handshake

A WebSocket connection doesn't just magically appear; it starts its life as a normal HTTP request. This is critical for security testing.

**The Process:**
The browser sends a standard HTTP `GET` request to the server, but adds specific headers asking for an "upgrade."
```http
GET /chat HTTP/1.1
Host: server.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
```

If the server agrees to open the persistent connection, it replies with an `HTTP 101 Switching Protocols` response:
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

Once that 101 response is sent, the HTTP protocol is thrown in the trash, and the connection becomes a pure, binary WebSocket stream.

**Where to Look (Golden Points):**
*   **The Attack Window:** Because the handshake is a normal HTTP request, it is vulnerable to all standard HTTP attacks (like Host Header Injection, HTTP Request Smuggling, or missing Authentication headers). If you can mess with the handshake, you can often compromise the entire WebSocket session before it even begins.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
