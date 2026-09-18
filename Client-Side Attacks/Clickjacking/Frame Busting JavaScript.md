# Frame Busting JavaScript

Before HTTP headers like `X-Frame-Options` were invented, developers had to rely on JavaScript to defend against clickjacking. They wrote scripts designed to "bust" out of an iframe if they detected they were trapped in one.

**The Classic Script:**
The logic was simple. The webpage would check: "Is my window the absolute top-level window in the browser?"
```javascript
if (top !== self) {
    // If I'm not the top window, I must be inside an iframe!
    // Force the top window to navigate to my URL, breaking the frame.
    top.location = self.location;
}
```

If a hacker tried to load this page in an iframe, the script would trigger, and the victim's entire browser would redirect to the real site, ruining the invisible trap.

**Why it's obsolete:**
Frame busting scripts are notoriously unreliable. Hackers found dozens of ways to bypass them. 
For example, a hacker could use HTML5 attributes on their iframe like `sandbox="allow-scripts allow-forms"`. By explicitly *not* including `allow-top-navigation`, the browser would prevent the victim site's JavaScript from changing the top URL, completely neutralizing the frame busting defense.

**Where to Look (Golden Points):**
*   **Legacy Code:** You will still see these scripts on older websites. If a site relies *only* on a JavaScript frame buster and doesn't use `X-Frame-Options` or CSP, you can almost certainly bypass it using iframe sandboxing techniques.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
