# Combining Clickjacking with CSRF

Clickjacking and Cross-Site Request Forgery (CSRF) are close cousins. Both involve tricking the victim's browser into performing an action on a trusted site.

**The CSRF Defense:**
A good defense against CSRF is an anti-CSRF token—a random, unpredictable string that must be submitted with every form (like a transfer request). Because the hacker doesn't know the token, they can't forge the request in the background.

**The Clickjacking Bypass:**
If a site is immune to CSRF because of tokens, a hacker will switch to Clickjacking. 

Clickjacking completely bypasses anti-CSRF tokens. Why? Because in a clickjacking attack, the victim is clicking on the *actual, real webpage* (it's just invisible). 
When the victim clicks the invisible "Submit" button, the real webpage automatically includes its own legitimate CSRF token in the request. The browser happily processes it.

**Where to Look (Golden Points):**
*   **The Fallback:** If you find a highly sensitive action (like "Delete Account") that is perfectly protected against CSRF, your immediate next step should be to check if it's protected against Clickjacking. If it lacks XFO or CSP headers, you can achieve the exact same malicious result via UI redressing.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
