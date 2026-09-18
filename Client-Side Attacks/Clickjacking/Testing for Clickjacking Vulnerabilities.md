# Testing for Clickjacking Vulnerabilities

Testing for clickjacking is one of the easiest vulnerabilities to manually verify. You don't need complex tools or proxies; you just need a basic HTML file.

**The Proof of Concept (PoC) HTML:**
Create a file named `test.html` on your desktop and paste this code into it:

```html
<html>
  <head>
    <title>Clickjacking Test</title>
  </head>
  <body>
    <h1>Clickjacking Test Page</h1>
    <p>If you see the target website below, it is vulnerable!</p>
    
    <iframe src="https://TARGET-WEBSITE.com/sensitive-page" 
            width="800" 
            height="600">
    </iframe>
  </body>
</html>
```

**The Execution:**
1. Replace `https://TARGET-WEBSITE.com/sensitive-page` with the URL you want to test (e.g., a settings page or a payment page).
2. Save the file.
3. Double-click the file to open it in your web browser.

**The Result:**
*   **Vulnerable:** If the target website successfully loads inside the box on your screen, it is vulnerable. It lacks `X-Frame-Options` and CSP `frame-ancestors`.
*   **Secure:** If the box remains blank, shows an error icon, or says "Refused to connect," the site is properly protected against framing.

**Where to Look (Golden Points):**
*   **Test Authenticated Pages:** The most critical pages to test are those behind a login (account settings, billing). If you are logged into the target site in another tab, your test iframe should load the authenticated version of the page.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
