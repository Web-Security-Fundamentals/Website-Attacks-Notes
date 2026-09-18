# Tricking the Cache

To successfully pull off Web Cache Deception, you must find a way to manipulate the URL so that the Cache thinks it's a static file, but the Backend still processes it as a dynamic page. Hackers use several URL tricks to achieve this.

**1. Path Appending (The Classic):**
Simply adding a fake file to the end of a valid path.
`site.com/account/fake.css`
The backend sees `/account` and ignores `/fake.css`. The cache sees `.css` and caches it.

**2. Semicolon Injection (Path Parameters):**
In Java frameworks (like Spring or Tomcat), semicolons are used for matrix parameters. The backend ignores everything after a semicolon in a path segment.
`site.com/account;fake.js`
The Java backend processes `/account`. The cache sees `.js` and caches it.

**3. URL Encoded Newlines / Null Bytes:**
Sometimes caches parse URLs differently if they contain encoded characters.
`site.com/account%0a.jpg`
The backend might strip the newline (`%0a`) and load the account. The cache might see `.jpg` and cache it.

**Where to Look (Golden Points):**
*   **Fuzzing Delimiters:** When hunting for Deception, take a sensitive URL (like `/api/user_keys`) and append various delimiters followed by a static extension: `/api/user_keys/x.css`, `/api/user_keys;x.css`, `/api/user_keys?x.css`, `/api/user_keys%00.css`. Check the response headers to see if you get an `X-Cache: HIT`.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
