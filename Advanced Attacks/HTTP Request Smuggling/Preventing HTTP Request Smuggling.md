# Preventing HTTP Request Smuggling

Because Request Smuggling is an infrastructure flaw, fixing it requires changing how the servers talk to each other.

**1. End-to-End HTTP/2 (The Best Solution):**
The ultimate fix is to eliminate HTTP/1.1 entirely. If both the Front-End proxy and the Back-End application speak pure HTTP/2, smuggling is mathematically impossible because the binary framing mechanisms cannot be confused by text headers.

**2. Standardize Server Behavior:**
If you must use HTTP/1.1, ensure that the Front-End and Back-End servers are running the exact same software (e.g., both are HAProxy, or both are Nginx). If they are the same software, they will parse ambiguous headers identically, eliminating desynchronization.

**3. Strict Header Normalization:**
Configure the Front-End proxy to aggressively sanitize requests. 
*   If a request contains both `Content-Length` and `Transfer-Encoding`, the proxy must instantly drop the connection and block the user.
*   The proxy must strip out or normalize any obfuscated headers (like `Transfer-Encoding : chunked`).

**4. Disable Connection Reuse:**
If you disable TCP connection keep-alive between the Front-End and Back-End, every single HTTP request gets its own dedicated network pipe. If a request is smuggled, it dies when the connection is closed, preventing it from hijacking the next user. (However, this destroys server performance).

**Where to Look (Golden Points):**
*   **As a Tester:** Be incredibly careful when testing for smuggling on live systems. A poorly timed smuggled request can accidentally permanently hijack a real user's session or poison a cache, causing massive damage. Always use safe, non-destructive payloads (like inducing a time delay) during discovery.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
