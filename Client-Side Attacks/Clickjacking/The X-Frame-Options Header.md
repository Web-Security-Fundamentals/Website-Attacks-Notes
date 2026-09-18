# The X-Frame-Options Header

When clickjacking became a massive threat, browser developers introduced a simple defense mechanism: the `X-Frame-Options` (XFO) HTTP response header.

This is a rule that a web server can send to your browser, telling it whether or not the website is allowed to be put inside an iframe.

When a server sends a webpage, it can include one of two directives in the header:

**1. `X-Frame-Options: DENY`**
This is the nuclear option. It tells the browser, "Under absolutely no circumstances is this page allowed to be displayed inside an iframe." Even if the iframe is on the exact same website, the browser will refuse to load it and will show an error instead.

**2. `X-Frame-Options: SAMEORIGIN`**
This is the more common, flexible option. It tells the browser, "You can put this page in an iframe, but ONLY if the outer website is the exact same domain as me." 
If `bank.com` tries to iframe `bank.com/transfer`, it works. If `evil.com` tries to iframe `bank.com/transfer`, the browser blocks it.

**Where to Look (Golden Points):**
*   **Header Inspection:** Use Burp Suite or your browser's Developer Tools (Network tab) to look at the HTTP response headers of a sensitive page (like the settings or payment page). If you do not see the `X-Frame-Options` header, the site is almost certainly vulnerable.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
