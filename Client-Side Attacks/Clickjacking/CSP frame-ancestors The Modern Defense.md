# CSP frame-ancestors: The Modern Defense

While `X-Frame-Options` was a great first step, it had limitations. What if you wanted to allow three specific, trusted partner websites to iframe your page, but block everyone else? `X-Frame-Options` couldn't do that (it only had DENY or SAMEORIGIN).

To solve this, a much more powerful and modern defense was created inside the **Content-Security-Policy (CSP)** header, using a directive called `frame-ancestors`.

`frame-ancestors` does exactly what its name suggests: it tells the browser exactly which "ancestors" (parent websites) are allowed to frame the current page.

**Examples:**
*   `Content-Security-Policy: frame-ancestors 'none';` (Exactly the same as XFO: DENY. Blocks all framing.)
*   `Content-Security-Policy: frame-ancestors 'self';` (Exactly the same as XFO: SAMEORIGIN. Only allows the same site.)
*   `Content-Security-Policy: frame-ancestors https://trusted-partner.com https://another-site.com;` (This is the superpower. It explicitly whitelists only those two domains to frame the page, and blocks everyone else.)

**Where to Look (Golden Points):**
*   **The Modern Standard:** CSP `frame-ancestors` is the modern standard and obsoletes `X-Frame-Options`. If a site has both, modern browsers will ignore XFO and follow the CSP rule. When auditing a site, check the CSP header. If `frame-ancestors` is missing or set to `*` (wildcard), the site is vulnerable.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
