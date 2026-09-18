# Bypassing Front-End Security (WAF Bypass)

Many companies put a Web Application Firewall (WAF) or a security proxy on the Front-End to block malicious traffic. For example, the Front-End is configured to block any request trying to access the `/admin` panel.

Request Smuggling allows a hacker to completely blindfold the Front-End security guard.

**The Exploit:**
The hacker wants to reach `/admin`, but knows the Front-End will block it.
They construct a CL.TE smuggling attack:

```http
POST /public-safe-page HTTP/1.1
Host: bank.com
Content-Length: 48
Transfer-Encoding: chunked

0

GET /admin HTTP/1.1
Host: localhost

```

**How it works:**
1. The Front-End (WAF) looks at the top of the request. It sees `POST /public-safe-page`. It checks its security rules. "Public pages are fine," it says, and allows the request through.
2. The Back-End receives it. Because of the chunked `0`, it stops reading. 
3. The smuggled `GET /admin` request is left on the pipe.
4. The Back-End processes `GET /admin` as if it were a brand new, separate request originating from inside the trusted network. The admin panel is accessed.

The WAF never even saw the `/admin` request because it was hidden inside the body of the `public-safe-page` request.

**Where to Look (Golden Points):**
*   **Internal Routing:** This is the primary way hackers access internal dashboards, metrics endpoints, or bypass geographic restrictions enforced by Front-End load balancers.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
