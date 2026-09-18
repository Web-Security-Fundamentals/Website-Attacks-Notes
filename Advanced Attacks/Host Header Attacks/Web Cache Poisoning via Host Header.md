# Web Cache Poisoning via Host Header

To make websites load faster, companies use Web Caches (like Cloudflare, Varnish, or Akamai). A cache sits in front of the web server. When User A asks for the homepage, the cache fetches it, saves a copy, and gives it to User A. When User B asks for the homepage a second later, the cache just gives them the saved copy instantly without bothering the main server.

**The Flaw:**
Web caches usually decide what to save based on the URL and the Host header. However, if the backend application uses the Host header to dynamically generate content (like URLs for JavaScript files) but the *cache doesn't realize the Host header is important*, you have a recipe for disaster.

**The Exploit:**
1. The hacker sends a request for the homepage, but poisons the Host header:
   `Host: evil.com`
2. The backend server processes it, and dynamically generates the HTML. Because of the poisoned header, it writes: `<script src="https://evil.com/main.js"></script>`.
3. The server sends this poisoned HTML back.
4. **The Catch:** The Web Cache intercepts this response. It says, "Ah, the homepage! I'll save a copy of this to serve to the next 10,000 visitors."
5. For the next hour, every legitimate user who visits the website gets served the poisoned cached copy. Their browsers automatically reach out to `evil.com` to download and execute the hacker's malicious JavaScript (a massive, unpreventable XSS attack).

**Where to Look (Golden Points):**
*   **Look for Reflection:** Send a request with `Host: your-server.com`. Look at the HTML response. If your server name appears anywhere in the HTML (especially in `<link>`, `<script>`, or `<meta>` tags), the site is ripe for cache poisoning.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
