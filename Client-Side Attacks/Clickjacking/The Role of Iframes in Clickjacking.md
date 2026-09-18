# The Role of Iframes in Clickjacking

The `<iframe>` (Inline Frame) is the core weapon of a clickjacking attack. 

An iframe is an HTML element that allows a web developer to embed one website completely inside another website. Think of it like a picture-in-picture window on a TV. You can have `evil.com` load a window showing `bank.com`.

**Why Hackers Need It:**
For clickjacking to work, the victim must click on the actual, legitimate target website (so that their cookies are sent and the action is authenticated). The hacker cannot just create a fake button that says "Transfer Money."

By using an iframe, the hacker forces the victim's browser to load the *real* bank website. The hacker then uses CSS to manipulate that iframe:
1.  `opacity: 0.0` or `opacity: 0.001`: Makes the iframe invisible to the human eye, but the browser still knows it's there.
2.  `z-index`: A CSS property that controls the "stacking order." The hacker sets a high z-index to ensure the invisible bank iframe is physically layered *on top* of the hacker's visible bait website.
3.  `pointer-events: none`: Hackers will use this on their own bait elements to ensure the click passes through them and hits the iframe.

**Where to Look (Golden Points):**
*   **Testing for Vulnerability:** The simplest way to test if a site is vulnerable is to create a blank HTML file on your own computer, add `<iframe src="https://target-site.com"></iframe>`, and open it in your browser. If the target site loads successfully inside the frame, it is vulnerable to clickjacking.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
