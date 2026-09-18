# What is CORS?

The Same-Origin Policy (SOP) is great for security, but it's terrible for modern web development. 

Today, websites are built using distinct parts. The frontend (the UI) might live at `https://mywebsite.com`, but it needs to fetch data from a backend API living at `https://api.mywebsite.com`.

Because those are two different subdomains, the browser's SOP will block the frontend from reading the API's data.

**The Solution: CORS**
Cross-Origin Resource Sharing (CORS) is a controlled loophole. It is a way for a server to tell the browser: *"Hey, I know SOP usually blocks this, but I officially give permission for Origin A to read my data."*

**How it works (The Handshake):**
1.  The browser on `mywebsite.com` wants data from `api.mywebsite.com`.
2.  The browser sends a request with a special header: `Origin: https://mywebsite.com`.
3.  The API receives it, checks its rules, and replies with a special header: `Access-Control-Allow-Origin: https://mywebsite.com`.
4.  The browser sees the permission slip, relaxes the SOP rule, and allows the JavaScript to read the data.

**Where to Look (Golden Points):**
*   **The Vulnerability:** CORS itself is not a vulnerability; it's a security feature. The vulnerability happens when developers configure CORS incorrectly, accidentally giving permission to *everyone* (including hackers) instead of just their trusted frontends.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
