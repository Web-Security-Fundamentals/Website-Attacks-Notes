# Delivering XSS via Cache Poisoning

The ultimate goal of Cache Poisoning is usually to deliver Stored Cross-Site Scripting (XSS) to massive amounts of users.

**The Setup:**
The hacker finds that the `User-Agent` header is unkeyed by the cache, but the backend reflects it into the page source (e.g., `<p>You are using: [USER-AGENT]</p>`).

**The Exploit:**
1. The hacker sends a request for the homepage (`/`).
2. They modify the `User-Agent` header to contain an XSS payload:
   `User-Agent: <script>alert(document.cookie)</script>`
3. The backend reflects it. The cache saves the poisoned homepage.
4. Anyone visiting the homepage will execute the XSS.

**The Catch (Timing):**
Caches don't hold data forever. They have a Time-to-Live (TTL). If the TTL is 60 seconds, the poisoned page will disappear after a minute.
To keep the site poisoned permanently, the hacker writes a simple script that constantly monitors the site's `Age` header. Every 59 seconds, just before the cache expires, the script sends the malicious payload again, ensuring the cache refreshes with the poisoned version, locking the site in a permanent state of XSS.

**Where to Look (Golden Points):**
*   **The TTL Window:** Before executing an attack on a live endpoint (even a safe cache buster), observe the `Cache-Control` max-age. If it's cached for 30 days, be incredibly careful. If you accidentally poison a live parameter, you will break the site for a month and alert the entire security team.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
