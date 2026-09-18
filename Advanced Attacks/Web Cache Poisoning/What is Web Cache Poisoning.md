# What is Web Cache Poisoning?

Web Cache Poisoning is an advanced vulnerability where a hacker injects malicious code (usually Cross-Site Scripting, XSS) into a public web cache (like Cloudflare or Varnish). 

Once the cache is "poisoned," it serves the hacker's malicious code to every legitimate user who visits the website, without the hacker ever having to compromise the actual backend server.

**The Flaw:**
Caches save copies of web pages to serve them faster. They use a "Cache Key" (usually the URL) to identify the page. If User A asks for `/home`, the cache saves it. When User B asks for `/home`, the cache serves the saved copy.

Cache Poisoning happens when a hacker finds a way to alter the HTML of `/home` using a hidden HTTP header that the cache *ignores* when creating the Cache Key, but the backend server *uses* to generate the HTML.

**The Exploit:**
1. The hacker sends a request for `/home` with a malicious hidden header.
2. The backend server reads the malicious header and embeds the hacker's XSS payload into the HTML.
3. The cache intercepts the response. Because it ignores the hidden header, it thinks this is the normal, safe version of `/home`. It caches the poisoned page.
4. For the next hour, anyone who visits `/home` downloads the poisoned cached copy and gets infected.

**Where to Look (Golden Points):**
*   **High Impact:** Unlike Reflected XSS (where you have to trick a victim into clicking a specific, ugly link), Cache Poisoning turns the main homepage of a website into a weapon. Every normal visitor is automatically attacked.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
