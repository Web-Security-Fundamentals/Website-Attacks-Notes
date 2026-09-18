# Host Header Cache Poisoning

We discussed Host Header Injection previously, but its most devastating application is when it is combined with a Web Cache.

**The Flaw:**
Some misconfigured caches do not include the `Host` header in the Cache Key. They only use the URL path. 
More commonly, the cache *does* use the `Host` header, but the backend application uses a completely different header (like `X-Forwarded-Host`) to generate URLs, leading to a mismatch.

**The Exploit (Password Reset / Open Redirect):**
1. The application uses the `Host` header to generate dynamic links for importing JavaScript files.
2. The hacker sends a request for the main dashboard:
   `GET /dashboard HTTP/1.1`
   `Host: evil.com`
3. The backend generates the HTML: `<script src="https://evil.com/app.js"></script>`
4. The cache saves this response.
5. Every legitimate user who logs into their dashboard receives the poisoned cached copy, their browser downloads `app.js` from the hacker's server, and their accounts are compromised via XSS.

**Where to Look (Golden Points):**
*   **Duplicate Host Headers:** If the cache strictly requires a valid `Host` header, try providing two!
    `Host: bank.com`
    `Host: evil.com`
    The cache might use the first one for the Cache Key, but the backend might use the second one to generate the HTML, successfully poisoning the cache.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
