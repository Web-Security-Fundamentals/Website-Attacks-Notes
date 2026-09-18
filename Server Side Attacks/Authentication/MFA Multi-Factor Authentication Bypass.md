# MFA (Multi-Factor Authentication) Bypass

MFA (like getting a text message code or using Google Authenticator) is supposed to be the ultimate defense if a hacker steals your password. But if the website implements MFA poorly, hackers can completely sidestep it.

A bypass occurs when a hacker finds a logical loophole that lets them log in without ever providing the 6-digit code.

**Common Bypass Methods:**
1.  **Forced Browsing:** The hacker logs in with a stolen password. The site redirects them to `site.com/mfa_verify`. The hacker simply ignores this page and types `site.com/dashboard` in the URL bar. If the server doesn't strictly check the MFA status on the dashboard page, the hacker is in.
2.  **Parameter Tampering:** When the hacker submits the password, the server responds with a JSON message: `{"login": "success", "mfa_required": true}`. The hacker intercepts this server response on its way to their browser, changes it to `"mfa_required": false`, and the browser lets them in.
3.  **Brute-Forcing:** If the MFA code is a 4-digit PIN (only 10,000 possibilities) and the server doesn't limit how many times you can guess, the hacker can just automate guessing all 10,000 numbers in a few minutes.

**Where to Look (Golden Points):**
*   **The Transition Phase:** The most vulnerable moment is the split second between entering the password and entering the code. Intercept all traffic here. What happens if you drop the MFA request entirely?
*   **Alternative Endpoints:** Sometimes the main website enforces MFA, but the older mobile app API or a legacy login portal (`legacy.site.com/login`) doesn't. 

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
