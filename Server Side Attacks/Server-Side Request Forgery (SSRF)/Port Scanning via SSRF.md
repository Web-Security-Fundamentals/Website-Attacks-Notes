# Port Scanning via SSRF

When a hacker finds an SSRF vulnerability, they are essentially sitting blindfolded inside the company's private network. To figure out what to attack next, they use the SSRF to perform an internal "port scan."

They use an automated tool to send hundreds of requests through the SSRF, iterating through different internal IP addresses and port numbers (like `192.168.1.1:80`, `192.168.1.1:81`, `192.168.1.2:80`).

They watch how the web server responds to each request:
*   **200 OK:** The port is open, and a web server is running.
*   **Connection Refused:** The port is closed.
*   **Timeout:** The IP address doesn't exist, or a firewall is blocking it.

By analyzing these tiny clues, the hacker creates a complete map of the internal network, discovering hidden databases, development servers, and admin tools that were supposed to be safe from the public.

**Where to Look (Golden Points):**
*   **Error Messages:** Pay close attention to verbose error messages. If the SSRF returns "No route to host" vs "Connection refused," it tells you exactly how the internal network is structured.
*   **Time Delays:** In Blind SSRF, timing is everything. Use Burp Suite Intruder to hit internal IPs and sort the results by response time to find active internal servers.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
