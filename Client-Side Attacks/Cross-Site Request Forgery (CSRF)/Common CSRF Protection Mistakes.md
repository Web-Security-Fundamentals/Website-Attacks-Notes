# Common CSRF Protection Mistakes

Implementing CSRF defenses requires attention to detail. Here are the most common pitfalls:

1.  **Relying on the Referer Header:** Browsers usually send a `Referer` header telling the server where a request came from. Developers sometimes use this to block requests that don't come from their own site. However, hackers can easily suppress this header, and corporate proxies often strip it, causing legitimate users to be blocked.
2.  **Double Submit Cookies without Server State:** Some sites put the CSRF token in a cookie AND in a hidden form field, and just check if they match. If a hacker finds a minor vulnerability on a subdomain (like `blog.site.com`), they can force a fake cookie into the victim's browser, bypassing the protection entirely.
3.  **Not Protecting "Minor" Endpoints:** Developers fiercely protect the password change forms, but forget to protect the "Upload Avatar" form. A hacker can use CSRF to upload a malicious avatar file, which might lead to a larger compromise.

**Where to Look (Golden Points):**
*   **Referer Checks:** If a site has no CSRF tokens, try intercepting a request and deleting the `Referer` header. If it goes through, you've bypassed their defense.
*   **Subdomains:** Always check if a site relies on Double Submit Cookies. If they do, immediately start hunting for XSS on any related subdomains to forge the cookie.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
