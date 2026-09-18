# What is Server-Side Request Forgery (SSRF)?

Imagine you ask a friend to go into a restricted VIP room and fetch a specific drink for you. Because they are on the VIP list, the bouncer lets them in. 

Server-Side Request Forgery (SSRF) is exactly like this, but with web servers. 

A website often needs to fetch data from other websites (like grabbing an image from a URL you provide). SSRF happens when a hacker provides a malicious URL, tricking the website into fetching data from its own private, internal network instead of the public internet. 

Because the request is coming from the trusted web server itself, internal firewalls act like the bouncer and let the request through, allowing the hacker to access highly restricted databases and admin panels.

**Where to Look (Golden Points):**
*   **URL Inputs:** Any feature where you supply a URL for the server to process. (e.g., "Import Profile Picture from URL", "Webhook Integration", "Translate this Webpage").
*   **Hidden API calls:** Look at network traffic in your browser. Sometimes the frontend sends a parameter like `endpoint=api.google.com` to the backend. Try changing it.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
