# CL.TE Smuggling (Content-Length / Transfer-Encoding)

In a CL.TE attack, the Front-End server uses the `Content-Length` header, and the Back-End server uses the `Transfer-Encoding` header.

**The Malicious Request:**
```http
POST / HTTP/1.1
Host: bank.com
Content-Length: 13
Transfer-Encoding: chunked

0

SMUGGLED_DATA
```

**How it plays out:**
1.  **The Front-End (CL):** The Front-End reads `Content-Length: 13`. It counts 13 bytes down into the body, which perfectly encompasses the `0`, the blank lines, and `SMUGGLED_DATA`. It says, "Okay, this is one complete request," and forwards the whole thing down the pipe.
2.  **The Back-End (TE):** The Back-End receives it and prioritizes `Transfer-Encoding: chunked`. 
3.  It reads the body. It immediately sees the `0`. 
4.  In chunked encoding, a `0` means "End of Message." 
5.  The Back-End says, "Great, the request is finished!" and stops reading.
6.  But `SMUGGLED_DATA` is still sitting in the network pipe! The Back-End thinks it's the beginning of the *next* user's request.

When Victim Bob sends a normal `GET /profile` request a millisecond later, the Back-End stitches them together:
`SMUGGLED_DATAGET /profile HTTP/1.1`

Bob's request is completely hijacked by the hacker's smuggled prefix.

**Where to Look (Golden Points):**
*   **Timeout Testing:** To test for CL.TE, send a request where the CL is artificially large. If the Front-End uses CL, it will wait for you to send more data (a timeout). If the Front-End uses TE, it will finish instantly.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
