# Evading WAFs with WebSocket Fragmentation

Web Application Firewalls (WAFs) are usually designed to read HTTP requests. They struggle to analyze the continuous, binary stream of a WebSocket connection.

To make things harder for defenders, the WebSocket protocol supports **Fragmentation**.

**The Concept:**
If you want to send a large message, you don't have to send it all at once. You can chop it into tiny pieces (frames) and send them one by one. The server will reassemble them before processing.

**The Exploit (Smuggling an XSS Payload):**
The hacker wants to send `<script>alert(1)</script>`.
If they send it in one WebSocket frame, a smart WAF might catch the word `<script>` and drop the connection.

Instead, the hacker uses a tool to fragment the message into microscopic chunks:
*   Frame 1: `<sc`
*   Frame 2: `ri`
*   Frame 3: `pt>al`
*   Frame 4: `ert(1)</script>`

The WAF inspects each frame individually. It sees `<sc`, decides it's harmless, and lets it through. 
Once all the tiny frames reach the backend server, the server pieces them together into the full `<script>` payload and executes it, completely bypassing the WAF.

**Where to Look (Golden Points):**
*   **Burp Extensions:** Testing fragmentation manually is difficult. Use extensions like "WebSocket Turbo Intruder" in Burp Suite to automatically fragment malicious payloads to test if the backend WAF can reconstruct and block them.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
