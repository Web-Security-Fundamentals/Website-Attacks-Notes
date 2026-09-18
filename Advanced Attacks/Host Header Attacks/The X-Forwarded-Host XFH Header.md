# The X-Forwarded-Host (XFH) Header

In complex corporate networks, web requests usually pass through a Reverse Proxy or a Load Balancer before reaching the actual backend server.

When the proxy receives the request, it often changes the `Host` header to point to the internal backend server (e.g., `Host: internal-app-server-01`).

To help the backend server remember what domain the user *actually* typed into their browser (e.g., `bank.com`), the proxy adds a new header:
`X-Forwarded-Host: bank.com`

**The Vulnerability:**
Many backend applications (especially frameworks like Django or older PHP setups) are programmed to trust `X-Forwarded-Host` *more* than the standard `Host` header.

**The Exploit:**
If the network architecture is misconfigured, a hacker can simply manually add this header to their request:
`Host: bank.com`
`X-Forwarded-Host: evil.com`

The security systems see `Host: bank.com` and let it through. But when the application generates a password reset link or a cacheable page, it prioritizes the `X-Forwarded-Host` header, using `evil.com` to build the malicious URLs.

**Where to Look (Golden Points):**
*   **The Secret Headers:** Never just test the `Host` header. Always inject `X-Forwarded-Host`, `X-Forwarded-Server`, `X-Host`, and `Forwarded` headers into your requests with your own domain name. See if the application reflects your domain in the response.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
