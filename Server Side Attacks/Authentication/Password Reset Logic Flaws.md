# Password Reset Logic Flaws

The "Forgot Password" feature is one of the most complex pieces of authentication logic, making it a playground for hackers. A flaw here means a hacker can hijack an account without needing the victim's password or email.

**1. Token Leakage:** 
When you click "Reset Password," the site emails you a secret link (e.g., `site.com/reset?token=123xyz`). If you click that link, and the page loads external content (like Google Analytics or an external image), the secret URL (including the token) is often sent to those third parties via the `Referer` header. A hacker monitoring those third parties can grab the token and reset your password.

**2. Host Header Poisoning:**
When generating the password reset email, the server needs to know its own domain name to build the link (e.g., `https://[DOMAIN]/reset`). It often gets this from the HTTP `Host` header sent by the user. A hacker intercepts the password reset request for your account and changes the Host header to `evil.com`. The server emails you a link that says `https://evil.com/reset?token=123xyz`. If you click it, the token goes to the hacker.

**3. Parameter Pollution / Tampering:**
A hacker intercepts the reset request and provides two emails: 
`POST /reset -> email=victim@email.com&email=hacker@email.com`. 
A confused backend might generate a valid reset token for the victim, but send the email to the hacker!

**Where to Look (Golden Points):**
*   **The Reset Link:** Request a password reset for yourself. Look at the link. Is the token just a predictable number (like a timestamp or user ID)?
*   **The Request:** Intercept the request where you submit the new password. Does it include your username or email in a hidden field? What happens if you change it to the admin's username?

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
