# TE.TE Smuggling (Obfuscation)

In TE.TE, both the Front-End and the Back-End servers support the `Transfer-Encoding` header. This sounds secure, because they should both agree on the length of the message.

However, hackers can exploit it by **obfuscating** (hiding) the header so that only one of the servers recognizes it. 

**The Exploit:**
The hacker sends a request with two TE headers, or one heavily mutated one:
```http
Transfer-Encoding: chunked
Transfer-Encoding: xchunked
```
Or:
```http
Transfer-Encoding : chunked
```
Or:
```http
X: X[
]Transfer-Encoding: chunked
```

**How it plays out:**
1. The Front-End server might be strictly coded. It sees `Transfer-Encoding : chunked` (with a space), decides it's invalid, ignores it, and falls back to using `Content-Length`.
2. The Back-End server might be more lenient. It sees the space, strips it out, and happily processes it as `Transfer-Encoding`.

Because the hacker tricked the servers into disagreeing on which header to use, they have successfully forced a TE.TE situation to become a CL.TE or TE.CL attack!

**Where to Look (Golden Points):**
*   **Fuzzing Headers:** Exploiting TE.TE requires patience. You must run a fuzzer that alters the TE header using tabs, spaces, weird capitalization, and carriage returns (``), trying to find the exact anomaly that causes one server to drop the header while the other accepts it.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
