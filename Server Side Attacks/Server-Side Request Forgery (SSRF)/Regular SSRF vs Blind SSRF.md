# Regular SSRF vs. Blind SSRF

**Regular (In-Band) SSRF:**
This is the jackpot for a hacker. The vulnerable server makes the request to the internal network, grabs the response (like the HTML of an internal admin panel), and shows it directly to the hacker on the screen. It is easy to exploit and confirms the vulnerability immediately.

**Blind SSRF:**
This is much harder. The vulnerable server takes the hacker's URL, makes the request in the background, but **never shows the response**. It might just say "Webhook saved!" regardless of what happened.

Even though the hacker can't see the data, they can still do damage:
*   They can map the internal network by measuring how long the server takes to respond (if it takes 10 seconds, the IP exists but is blocked; if it's instant, the port is closed).
*   They can fire exploits blindly at internal services, hoping one sticks.

**Where to Look (Golden Points):**
*   **Webhooks & Notifications:** Features that promise to "ping" you when an event happens are prime targets for Blind SSRF.
*   **Out-of-Band (OOB) Testing:** To test for Blind SSRF, provide a URL you control (like a Burp Collaborator link). If you receive a ping from the server in the background, you have confirmed Blind SSRF.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
