# TE.CL Smuggling (Transfer-Encoding / Content-Length)

TE.CL is the exact reverse. The Front-End server prioritizes `Transfer-Encoding`, while the Back-End server prioritizes `Content-Length`.

**The Malicious Request:**
```http
POST / HTTP/1.1
Host: bank.com
Content-Length: 3
Transfer-Encoding: chunked

8
SMUGGLED
0

```
*(Note: '8' is hex for 8 bytes. The word SMUGGLED is 8 bytes).*

**How it plays out:**
1.  **The Front-End (TE):** The Front-End reads `Transfer-Encoding: chunked`. It processes the chunks: it reads the `8`, reads `SMUGGLED`, reads the `0`, and says, "End of message." It forwards the entire thing down the pipe as one valid request.
2.  **The Back-End (CL):** The Back-End receives it and prioritizes `Content-Length: 3`.
3.  It reads exactly 3 bytes into the body. Those 3 bytes are `8
` (the chunk size indicator). 
4.  The Back-End says, "Great, I got my 3 bytes. The request is finished!"
5.  But the word `SMUGGLED
0

` is left sitting dead in the network pipe.

Again, when the next innocent user sends their request, it crashes into the hacker's dead data, hijacking the innocent user's session.

**Where to Look (Golden Points):**
*   **The Danger:** TE.CL is often harder to exploit manually because you have to calculate the chunk sizes perfectly, but the impact is identical.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
