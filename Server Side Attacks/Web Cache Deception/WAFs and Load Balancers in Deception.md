# WAFs and Load Balancers in Deception

Web Cache Deception isn't just about CDNs like Cloudflare. Internal infrastructure like Web Application Firewalls (WAFs), Load Balancers, or Reverse Proxies (like Nginx or HAProxy) can also be tricked into causing deception.

**The Architecture Flaw:**
Often, companies place an Nginx server in front of their main application. They configure Nginx to act as a local cache to reduce the load on the backend database.

`location ~* \.(css|js|png|jpg|gif)$ { expires 30d; }`

This simple Nginx rule says: "If the file ends in one of these extensions, cache it for 30 days."

**The Exploit:**
Because this rule is so simple, it falls victim to the exact same attack.
The hacker accesses `/api/get_private_user_data/fake.jpg`.
Nginx sees the `.jpg` and caches it. The backend Java/Node application ignores the `fake.jpg` and serves the private JSON data.
Nginx caches the highly sensitive JSON data, making it publicly accessible to anyone who requests that specific `.jpg` URL.

**Where to Look (Golden Points):**
*   **Internal Caches:** Even if a site doesn't use a massive external CDN, always test for deception. Internal proxies and load balancers are frequently configured with aggressive caching rules by DevOps teams trying to optimize performance, accidentally creating massive security holes.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
