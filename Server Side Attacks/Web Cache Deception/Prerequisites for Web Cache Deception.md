# Prerequisites for Web Cache Deception

Web Cache Deception is not a universal vulnerability. It requires a "perfect storm" of three specific conditions to exist simultaneously. If any one of these is missing, the attack fails.

**1. The Cache Rule:**
The website must sit behind a web cache (CDN or reverse proxy) that is configured to cache files based on their extension (e.g., caching everything ending in `.jpg`) or specific directories.

**2. Backend Path Tolerance:**
The backend application must be lenient. When it receives a request for `/profile/nonexistent.css`, it must ignore the `/nonexistent.css` part and successfully load the dynamic `/profile` page anyway. If the backend strictly returns a 404 error for invalid paths, the attack fails.

**3. Cache Ignorance of Content-Type:**
When the backend sends the `/profile` page, it sends it with the header `Content-Type: text/html`.
For the attack to work, the Cache must be configured to *ignore* this header. The Cache must say, "The URL ended in `.css`, so I'm caching it, even though the server is screaming that it's actually HTML."

**Where to Look (Golden Points):**
*   **The Checklist:** When testing, check off all three prerequisites. First, find an endpoint that ignores junk at the end of the URL. Second, append `.css` and see if the page still loads. Third, check the response headers for `X-Cache: HIT`. If you get all three, you have a critical vulnerability.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
