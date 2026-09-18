# Preventing Host Header Attacks

Preventing Host header attacks requires a shift in how developers view HTTP requests: **You cannot trust any data provided by the client, including headers.**

**1. Absolute URLs in Configuration (The Best Way):**
A web application should never try to guess its own domain name by reading the HTTP request. 
Instead, the domain name should be hardcoded in a secure configuration file (e.g., `BASE_URL = "https://www.bank.com"`). 
When generating a password reset link, the code should grab `BASE_URL` from the configuration, completely ignoring whatever the user sent in the Host header.

**2. Strict Host Validation (Whitelist):**
At the very first layer of the network (the Web Server like Nginx or Apache), there must be a strict whitelist. 
The server should be configured to say: "If the Host header does not exactly match `bank.com` or `www.bank.com`, instantly drop the connection or return a 400 Bad Request error." It should not forward the request to the backend application at all.

**3. Ignore X-Forwarded-Host unless required:**
Backend frameworks should be configured to ignore `X-Forwarded-Host` by default. If the network architecture absolutely requires it, the proxy must be configured to overwrite any user-provided `X-Forwarded-Host` headers with the legitimate value before passing it to the backend.

**Where to Look (Golden Points):**
*   **As a Tester:** If a developer tells you they "fixed" the vulnerability, always test it again using the bypass techniques (absolute URLs, space injection, X-Forwarded-Host). Developers frequently apply band-aids to the frontend proxy while leaving the vulnerable logic in the backend untouched.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
