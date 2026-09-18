# Advanced SSRF: Reading Files and Running Code

We usually think of SSRF as making `http://` requests. But the tools web servers use to fetch URLs are often much more powerful and support other "protocols."

If the developer didn't lock down the feature, a hacker can use these protocols to cause massive damage.

**Reading Local Files:**
Instead of `http://`, the hacker uses the `file://` protocol. 
Payload: `file:///etc/passwd` (Linux) or `file:///C:/Windows/win.ini` (Windows).
The server will bypass the network entirely, read its own system files, and show them to the hacker.

**Executing Code (The Gopher Protocol):**
Some servers support an ancient protocol called `gopher://`. This is a hacker favorite because it lets you send raw, perfectly formatted data to internal ports. 
A hacker can use `gopher://` to talk directly to internal databases (like Redis or Memcached) that don't have passwords. They can inject commands to overwrite system files or write a malicious script, resulting in a full server takeover (RCE).

**Where to Look (Golden Points):**
*   **Protocol Fuzzing:** Whenever you find an SSRF, immediately try `file:///etc/passwd`. If it works, you have a critical Local File Inclusion (LFI) vulnerability.
*   **Dict and FTP:** Try `dict://127.0.0.1:22` to see if the server responds with SSH banners, proving internal port access.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
