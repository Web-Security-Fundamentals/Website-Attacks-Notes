# The Problem with Blacklists

When fixing SSRF, developers often take the easy way out: they write a "blacklist." They write a rule that says, "If the user types 'localhost' or '127.0.0.1', block the request."

This is a terrible security practice because it's impossible to predict every clever trick a hacker might use.

Hackers bypass blacklists constantly because:
1.  **IPs have many faces:** As mentioned, `127.0.0.1` can be written as `0x7f000001` in hex. A simple blacklist won't catch it, but the backend server will still connect to it.
2.  **DNS Tricks:** Hackers can just register a domain name and point it to an internal IP. The blacklist sees `safe.com` and allows it, unaware that `safe.com` resolves to an internal database.
3.  **Open Redirects:** A hacker provides a completely safe, public URL. The blacklist approves it. But when the server visits that URL, the hacker's server tells it to redirect to `localhost`. The server blindly follows the redirect, bypassing the blacklist entirely.

**Where to Look (Golden Points):**
*   **Fuzzing:** If you hit a block page, don't give up. Use a list of SSRF bypass payloads (found in resources like PayloadsAllTheThings) and fuzz the input. A blacklist will almost always have a hole in it.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
