# HTTP/2 Downgrade Attacks (H2.TE / H2.CL)

HTTP/2 was supposed to fix Request Smuggling forever. Instead of using complex text-based headers like `Content-Length` or `Transfer-Encoding`, HTTP/2 uses strict, binary frames to determine where a message ends. You cannot smuggle text in a pure HTTP/2 environment.

**The Flaw (The Downgrade):**
To ensure older applications still work, many modern Front-End servers (like Cloudflare) speak HTTP/2 to the public internet, but then **downgrade** (translate) the request back into HTTP/1.1 text before sending it to the Back-End server.

**The Exploit:**
1. In HTTP/2, you can inject whatever headers you want without worrying about formatting. The hacker injects a custom header via HTTP/2: `transfer-encoding: chunked`.
2. The Front-End (HTTP/2) doesn't care about this header because it uses binary frames for length. It accepts the request.
3. The Front-End translates the request into HTTP/1.1 text to send to the Back-End. It blindly copies the hacker's `Transfer-Encoding: chunked` header into the text.
4. The Back-End receives the HTTP/1.1 text. It sees the `chunked` header, processes the chunks, stops at the `0`, and leaves the smuggled data on the pipe.

Because the Front-End used HTTP/2 and the Back-End used HTTP/1.1, a lethal desynchronization occurred.

**Where to Look (Golden Points):**
*   **Modern Infrastructure:** Don't assume a site is safe just because it uses HTTP/2. Use tools like Burp Suite's HTTP/2 features to inject CL and TE headers into the binary stream to test if the backend downgrade process is vulnerable.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
