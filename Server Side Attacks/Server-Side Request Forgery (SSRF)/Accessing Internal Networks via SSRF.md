# Accessing Internal Networks via SSRF

Most companies have a public-facing web server, and a private, internal network (the backend). The public can only talk to the web server. The web server talks to the private network (databases, internal admin tools, caches).

If an attacker finds an SSRF vulnerability on the public web server, they can use it as a pivot point.

Instead of asking the server to fetch `http://public-image.com/pic.jpg`, the hacker asks it to fetch `http://localhost/admin` or `http://192.168.1.50/internal-api`.

The web server blindly makes the request to its own internal network. The internal systems see the request coming from the trusted web server and respond with sensitive data, which the web server then proudly displays back to the hacker.

**Where to Look (Golden Points):**
*   **Localhost:** Try injecting `http://127.0.0.1`, `http://localhost`, or `http://0.0.0.0`. Look for internal admin panels that might be running on ports like `8080`, `8443`, or `8888`.
*   **Private IPs:** Try common internal IP ranges like `192.168.0.x`, `10.0.0.x`, or `172.16.0.x`.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
