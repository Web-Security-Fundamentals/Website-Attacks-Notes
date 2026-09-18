# Best Practices for Preventing SSRF

Instead of playing whack-a-mole with blacklists, developers must use a strict, defense-in-depth approach.

**1. Whitelists (The Gold Standard):**
If the application only ever needs to fetch data from three specific partner websites, write a whitelist. Block everything by default, and only allow exact matches to those three domains. 

**2. Disable Unused Protocols:**
Ensure the HTTP client library (like cURL) is configured to only allow `http://` and `https://`. Completely disable dangerous protocols like `file://`, `gopher://`, and `ftp://`.

**3. Network Isolation (Zero Trust):**
Assume the application code will eventually fail. Place the web server in a secure network zone. Configure firewalls so the web server physically cannot talk to internal databases or the AWS metadata IP (`169.254.169.254`) unless it is absolutely required for its job.

**4. Don't Follow Redirects:**
Configure the backend HTTP client to refuse redirects. If a redirect is necessary, the application must take the new URL and pass it through the security filters again before following it.

**Where to Look (Golden Points):**
*   **When reporting SSRF:** Always demonstrate the impact. Just proving the server can connect to a port isn't enough. Try to fetch cloud metadata, read a local file, or access an unprotected internal admin panel to show the true severity of the flaw.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
