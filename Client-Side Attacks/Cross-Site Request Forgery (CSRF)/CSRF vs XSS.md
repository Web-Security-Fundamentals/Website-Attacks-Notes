# CSRF vs. XSS

CSRF and XSS are often confused, but they are opposite types of attacks.

**XSS (Cross-Site Scripting):** 
The hacker attacks the **user**. They inject malicious code into a trusted website. When you visit the trusted website, the code runs in your browser and steals your data. The website is betraying the user's trust.

**CSRF (Cross-Site Request Forgery):**
The hacker attacks the **website**. They host malicious code on their own website. When you visit their site, they force your browser to send fake requests to a trusted website. The user's browser is betraying the website's trust.

XSS is generally much more dangerous. If a website has an XSS vulnerability, a hacker can use it to completely bypass any CSRF protections the site might have built.

**Where to Look (Golden Points):**
*   **CSRF:** Look for forms that submit data (POST requests) without any secret, unpredictable tokens.
*   **XSS:** Look for places where you can input text and see it displayed back on the screen.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
