# Injecting over WebSockets (XSS/SQLi)

WebSockets are just a transportation tunnel. The data traveling through that tunnel (JSON, XML, or raw text) is processed by the backend application just like standard HTTP POST data.

Therefore, every vulnerability that exists in standard web applications also exists inside WebSockets.

**The Exploit (XSS via Live Chat):**
1. You find a live customer support chat using WebSockets.
2. In the Burp Suite WebSockets history tab, you intercept the outbound message:
   `{"type": "chat", "message": "Hello"}`
3. You modify the message payload to include an XSS payload:
   `{"type": "chat", "message": "<script>alert(document.cookie)</script>"}`
4. The server receives the WebSocket frame and broadcasts it to the Customer Support Agent's dashboard.
5. If the dashboard doesn't sanitize the input, the XSS payload executes in the Agent's browser, stealing their admin session.

**Where to Look (Golden Points):**
*   **Treat it like an API:** Don't let the real-time nature of WebSockets intimidate you. Once the connection is open, look at the structure of the messages (usually JSON). Send standard payloads (SQL injection quotes, XXE payloads, Command Injection semicolons) directly into the WebSocket message fields and observe the server's response.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
