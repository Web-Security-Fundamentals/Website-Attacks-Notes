# Preventing Web Cache Deception

Preventing Web Cache Deception requires a coordinated effort between configuring the caching infrastructure and writing strict backend application logic.

**1. Strict Path Routing (Backend Fix):**
The application backend must be strictly configured to reject invalid paths. If the URL is `/profile`, it should load the profile. If the URL is `/profile/fake.css`, it should immediately return a `404 Not Found` error. It should never silently ignore unexpected path segments.

**2. Cache based on Content-Type, not URL (Infrastructure Fix):**
The caching server (CDN) should be configured to verify the `Content-Type` header before caching a file. Even if the URL ends in `.jpg`, if the backend server responds with `Content-Type: text/html`, the cache must refuse to save it.

**3. Use Cache-Control Headers:**
The backend application should explicitly send `Cache-Control: no-store, private` headers on every single page that contains user-specific or sensitive data. Modern CDNs are configured to respect these headers and will refuse to cache the page, even if the URL ends in a static extension.

**Where to Look (Golden Points):**
*   **As a Tester:** If an application claims to have fixed Web Cache Deception by removing the `.css` and `.jpg` cache rules, try testing `.json` or `.xml`. Developers often patch the obvious extensions but leave obscure ones (like `.woff2` or `.ico`) vulnerable.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
