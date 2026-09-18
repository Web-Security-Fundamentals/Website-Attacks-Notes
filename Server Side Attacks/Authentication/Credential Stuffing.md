# Credential Stuffing

Credential stuffing is a terrifyingly effective attack that relies on human psychology: people reuse passwords.

Every week, a major website gets hacked, and millions of usernames and passwords are leaked onto the dark web. Hackers download these massive lists of compromised accounts (called "combo lists").

In a credential stuffing attack, a hacker takes a list of a million usernames and passwords that were stolen from a site like LinkedIn or MySpace. They then use automated software to take that exact list and test it against a completely different website, like a bank or a Netflix clone.

Because a large percentage of people use the same password for everything, the hacker will successfully log into thousands of accounts on the new website, without having to do any actual "hacking" on the new site itself.

**Where to Look (Golden Points):**
*   **Testing Accounts:** As a pentester, you simulate this by creating test accounts with passwords known to be in public data breaches (like `password123`). If the site accepts it during registration without warning you that the password is compromised, the site is vulnerable to users bringing bad habits to their platform.
*   **Login Forms without Rate Limiting:** Credential stuffing requires testing thousands of accounts. If an API allows a single IP address to submit 500 login requests a minute, it is enabling credential stuffing.

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
