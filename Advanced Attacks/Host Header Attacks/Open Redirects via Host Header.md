# Open Redirects via Host Header

An Open Redirect occurs when a website allows a hacker to force users to be redirected to a malicious external site. 

While usually caused by URL parameters (like `?redirect=evil.com`), they are frequently caused by the application trusting the Host header.

**The Flaw:**
Developers often write logic to ensure users are using HTTPS instead of HTTP, or to enforce a specific domain structure (like forcing `www.`).
If you visit `http://bank.com`, the server sends an HTTP 302 Redirect:
`Location: https://[HOST_HEADER_VALUE]/`

**The Exploit:**
The hacker intercepts their request and changes the Host header:
`Host: evil-phishing-site.com`

The server obediently takes that header and builds the redirect:
`Location: https://evil-phishing-site.com/`

The hacker then distributes a link to the victim. (Usually this requires cache poisoning to be effective, or tricking a proxy server).

**Where to Look (Golden Points):**
*   **Status Codes 301 and 302:** Any time you see a web server respond with a redirect (301 or 302), instantly intercept it, change the Host header, and see if the `Location` header in the response changes to match your injection.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
