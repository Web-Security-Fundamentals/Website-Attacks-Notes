# Bypassing SSRF Filters

When developers try to fix SSRF, they often write a "blacklist" to block inputs like `127.0.0.1` or `localhost`. Hackers have clever ways to sneak past these filters.

**1. IP Obfuscation (Disguises):**
Computers understand IP addresses in many formats, but simple filters only look for the exact string `127.0.0.1`.
Hackers will write the IP in decimal (`http://2130706433/`), octal (`http://0177.0.0.1/`), or just drop zeros (`http://127.1/`). The filter lets it through, but the backend server still connects to localhost.

**2. DNS Rebinding (The Bait and Switch):**
If the filter is smart and checks the actual IP behind a domain name, hackers use DNS Rebinding.
The hacker gives a domain `safe.com`. The filter checks `safe.com` and sees it points to `8.8.8.8` (a public IP). It approves the request. 
However, the hacker set the DNS record to expire instantly. A millisecond later, when the server actually makes the HTTP request, it checks the IP again. This time, the hacker's DNS server replies with `127.0.0.1`. The filter is bypassed.

**Where to Look (Golden Points):**
*   **Bypass Testing:** If a site blocks `localhost`, always try `127.1`, `[::1]` (IPv6), or domains like `localtest.me` which automatically resolve to 127.0.0.1.
*   **Open Redirects:** If you find a page on the site that redirects users (e.g., `?redirect=google.com`), try passing THAT URL to the SSRF feature. The filter might trust its own domain, but the redirect will bounce the request to the internal network.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
