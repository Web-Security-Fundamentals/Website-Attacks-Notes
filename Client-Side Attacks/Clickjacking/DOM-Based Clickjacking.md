# DOM-Based Clickjacking

Traditional clickjacking relies on putting an entirely different website inside an `<iframe>`. 

DOM-based clickjacking (often related to DOM-based XSS) happens *within the same website*. It occurs when a vulnerability on the site allows a hacker to inject or manipulate the CSS or HTML structure of the page itself to redress the UI.

**The Exploit:**
Imagine a website has a vulnerability that allows a hacker to inject a small amount of HTML, but not full JavaScript (perhaps a weak XSS filter).

The hacker injects CSS to create a massive, invisible `<div>` block that covers the entire screen. They position it so that wherever the user clicks, they are actually clicking a specific, malicious link hidden within that div.

Alternatively, the hacker might use injected CSS to move the legitimate "Confirm Transfer" button so it hovers invisibly right over the "Play Video" button on the site.

**Why it's dangerous:**
Because the attack is happening entirely within the legitimate website's own DOM (Document Object Model), defenses like `X-Frame-Options` or CSP `frame-ancestors` are completely useless. Those only prevent *external* iframing.

**Where to Look (Golden Points):**
*   **CSS Injection:** Look for any place where user input can influence the CSS or inline styles of a page (e.g., a profile theme customizer). If you can inject `position: absolute` or `opacity`, you can likely perform DOM-based clickjacking.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
