# What is Web Cache Deception

Web Cache Deception is a vulnerability where a hacker tricks a caching server (like Cloudflare, Fastly, or Akamai) into saving a victim's highly sensitive, private data, making it publicly accessible to anyone on the internet.

**The Concept:**
To make websites fast, companies use caches to save "static" files.
*   **Static Files:** Images (`.jpg`), stylesheets (`.css`), and JavaScript (`.js`). These are the same for everyone, so the cache saves a copy and serves it to thousands of people.
*   **Dynamic Files:** Your bank account page (`/account`), your shopping cart (`/cart`). These are unique to you. The cache is strictly configured to *never* save these pages.

**The Attack:**
Web Cache Deception relies on confusing the cache. The hacker exploits a mismatch between how the Cache reads a URL and how the Backend Application reads a URL. The hacker forces the Cache to think a private page is a static image, tricking the cache into saving the private data for the world to see.

**Where to Look (Golden Points):**
*   **The Cache Indicators:** Before testing, you must confirm a cache exists. Send a request and look at the HTTP response headers. Look for `X-Cache: HIT`, `CF-Cache-Status: HIT`, or `Age: 12`. If you see these, the website is heavily cached and potentially vulnerable.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
