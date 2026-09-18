# The Importance of Static Extensions

Caches are designed to be extremely fast. To achieve this speed, they use simple Regex rules based on file extensions to determine what to cache. This is the core weakness Web Cache Deception exploits.

**The Target Extensions:**
Hackers specifically append extensions that are universally cached by CDNs. The most common targets are:
*   `.css` (Stylesheets)
*   `.js` (JavaScript)
*   `.jpg`, `.png`, `.gif`, `.svg` (Images)
*   `.woff`, `.ttf` (Web Fonts)
*   `.ico` (Icons)

**The Exploit Mechanic:**
If you trick a victim into visiting `site.com/settings/profile.css`, the CDN's Regex rule sees `\.css$` at the end of the URL string. 
It instantly flags the request: "This is safe to cache. I don't care what the backend says, I will save a public copy of this response."

When the backend responds with the user's private settings in HTML format, the CDN honors its initial flag, completely ignoring that the content isn't actually CSS, and saves the private HTML into the public cache.

**Where to Look (Golden Points):**
*   **Extension Hunting:** Not all extensions are cached by every CDN. Try them all. Some CDNs might cache `.css` but refuse to cache `.js` if the response doesn't have the correct Content-Type. By systematically appending different static extensions, you can map out the exact caching rules of the target CDN.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
