# Bypassing Validation with Multiple Headers

When developers realize their application is vulnerable to Host header attacks, they try to fix it by writing validation rules: "If the Host header isn't exactly `bank.com`, reject the request."

Hackers bypass this by confusing the server architecture. A modern web request passes through multiple layers (Load Balancers, Proxies, Web Servers) before hitting the application. These different layers often parse headers differently.

**1. Absolute URLs:**
Instead of `GET /path HTTP/1.1`, the hacker sends an absolute URL in the request line, while leaving the legitimate Host header intact:
`GET https://evil.com/path HTTP/1.1`
`Host: bank.com`
Some proxies prioritize the absolute URL over the Host header, causing the backend to get confused and use `evil.com`.

**2. Duplicate Host Headers:**
The hacker sends two Host headers:
`Host: bank.com`
`Host: evil.com`
The security proxy might look at the first one and approve it, while the backend application ignores the first one and uses the second one.

**3. Space Injection:**
`Host: bank.com`
` Host: evil.com` (Notice the space before the word Host)
Some older servers will treat the second one as the legitimate header because of parsing bugs.

**Where to Look (Golden Points):**
*   **The Fuzzing Game:** If a simple Host header replacement results in a "403 Forbidden" or "Invalid Host" error, do not give up. Use a tool like Burp Suite Intruder to try duplicate headers, absolute URLs, and space injections.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
