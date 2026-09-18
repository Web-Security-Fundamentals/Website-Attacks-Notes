# Smuggling to Poison Caches

As discussed in the Request Smuggling section, combining smuggling with a web cache is apocalyptic. It completely bypasses the need to find Unkeyed Inputs or tricky headers.

**The Concept:**
In standard cache poisoning, you must trick the backend into returning malicious HTML for a legitimate URL (like `/home`). 

With Request Smuggling, you don't trick the backend. You just smuggle a request for a malicious page, but you desynchronize the response so the cache saves it under the wrong URL.

**The Exploit:**
1. The hacker smuggles a request for their own malicious profile page (`/hacker-profile` which contains their XSS bio).
2. The innocent victim requests a critical file (`/main.js`).
3. The cache says, "I need to get `/main.js` and save it."
4. Because of the smuggling collision, the backend ignores the request for `/main.js` and instead responds to the smuggled request, returning the hacker's XSS-filled profile page.
5. The cache receives the hacker's profile page. It thinks it is the response for `/main.js`.
6. The cache saves the hacker's HTML profile under the Cache Key `/main.js`. 
7. Every user on the site downloads the HTML file instead of the JavaScript file, causing massive XSS and breaking the website completely.

**Where to Look (Golden Points):**
*   **The Ultimate Weapon:** Smuggling is the most reliable way to poison a cache because you don't rely on the application reflecting headers. If a site is vulnerable to Request Smuggling and uses a Front-End Cache, it is 100% vulnerable to devastating Cache Poisoning.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
