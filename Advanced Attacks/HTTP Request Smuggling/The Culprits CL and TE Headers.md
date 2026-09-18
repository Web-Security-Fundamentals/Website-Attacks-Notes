# The Culprits: CL and TE Headers

The entire smuggling attack revolves around two HTTP headers used to tell the server how big the body of the message is.

**1. Content-Length (CL):**
This is the simple way. It explicitly states the size in bytes.
`Content-Length: 42` (Means: The body is exactly 42 bytes long).

**2. Transfer-Encoding: chunked (TE):**
This is the complex way. It's used for streaming data when you don't know the final size yet. It sends the data in "chunks." Each chunk starts with its size in hexadecimal, followed by the data. A chunk of size `0` tells the server the message is finished.

**The Disaster:**
The HTTP standard states: *"If a request contains BOTH a Content-Length and a Transfer-Encoding header, you must ignore the Content-Length and use Transfer-Encoding."*

Smuggling happens when servers fail to follow this rule perfectly, or when hackers intentionally mutate the `Transfer-Encoding` header (e.g., `Transfer-Encoding: chunked`) so that one server recognizes it, but the other server fails to recognize it and falls back to using `Content-Length`.

When the Front-End uses one header (e.g., CL) to measure the message, and the Back-End uses the other header (e.g., TE), they disagree on where the message ends, leading to desynchronization.

**Where to Look (Golden Points):**
*   **The Clash:** Every smuggling attack involves sending both headers simultaneously and observing how the servers react.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
