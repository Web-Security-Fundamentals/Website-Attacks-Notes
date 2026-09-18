# Unencrypted WebSockets (ws:// vs wss://)

Just like HTTP has a secure version (HTTPS), WebSockets have a secure version: **WSS (WebSocket Secure)**. 
WSS wraps the entire WebSocket stream in TLS encryption, preventing anyone on the network from spying on the data.

**The Flaw (Mixed Content or Downgrades):**
If an application uses secure `https://` for the website, but initiates the WebSocket connection using unencrypted `ws://`, the entire stream of real-time data is sent in plain text across the internet.

**The Exploit (Man-in-the-Middle):**
1. A victim logs into their banking app while on public Wi-Fi at a coffee shop.
2. The app opens an unencrypted `ws://` connection to the bank's live chat support.
3. A hacker sitting in the coffee shop uses a packet sniffer (like Wireshark) to intercept the Wi-Fi traffic.
4. Because the WebSocket is unencrypted, the hacker can read the entire live chat conversation in plain text, stealing account numbers or personal details shared with the support agent.

**Where to Look (Golden Points):**
*   **The Scheme:** Always check the URL scheme of the WebSocket connection. If a site handles *any* sensitive data (auth tokens, chat messages, financial data) over `ws://` instead of `wss://`, it is a critical security failure.

<br>

# Prevention / Mitigation
*   **Validate the Origin Header:** Prevent Cross-Site WebSocket Hijacking (CSWSH) by configuring the server to strictly validate the `Origin` header during the initial HTTP handshake against a whitelist of approved domains.
*   **Authenticate and Authorize:** Do not assume a connection is safe just because the handshake was successful. Require authentication tokens (like a JWT) inside the initial WebSocket messages, and perform authorization checks on every sensitive action requested over the socket.
*   **Treat Messages as Untrusted Input:** The data flowing through a WebSocket is no different than HTTP POST data. You must strictly validate, sanitize, and encode all incoming WebSocket messages to prevent traditional flaws like XSS and SQLi.
