# Path Traversal and Cache Deception

Sometimes, appending a static extension like `/fake.css` breaks the backend application, causing it to return a 404 error instead of the victim's private data. 

Hackers use Path Traversal characters (`../` or `%2e%2e%2f`) to bypass this and manipulate how the Cache and the Backend interpret the URL.

**The Exploit:**
The hacker sends a link to the victim:
`https://site.com/images/..%2faccount`

**The Mismatch:**
1.  **The Cache (Cloudflare/Akamai):** The Cache looks at the URL. It sees the `/images/` directory at the start. It has a rule: "Cache everything inside the `/images/` folder." It ignores the `%2f` (encoded slash) and flags the request to be cached.
2.  **The Backend Server:** The backend server receives `/images/..%2faccount`. It decodes the `%2f` into a real slash, making the URL `/images/../account`. 
3.  The backend server executes the path traversal (`../` means "go up one folder"). It leaves the `/images/` folder and goes to `/account`.
4.  The backend serves the victim's private account page.
5.  The Cache receives the private page. Because it flagged the request as safe earlier (since it started with `/images/`), it caches the private data.

**Where to Look (Golden Points):**
*   **Normalization Differences:** This attack relies on the Cache and the Backend normalizing URLs differently. If the Cache doesn't decode URL encoding, but the backend does, you can use `%2e%2e%2f` to hide path traversal commands from the Cache while forcing the backend to execute them.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
