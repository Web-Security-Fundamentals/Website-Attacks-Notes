# Session Fixation Attacks

Session Fixation is a sneaky attack where a hacker tricks you into using a session cookie that they already control.

Normally, when you visit a website, the server gives you a brand new, random session cookie. When you log in, the server attaches your identity to that cookie.

But what if the website accepts a cookie that you *already* have?

**The Attack:**
1.  **The Trap:** The hacker visits a banking website and gets a generic, anonymous session cookie (e.g., `session=HACKER_COOKIE_123`).
2.  **The Bait:** The hacker sends you a link to the bank, but they force your browser to use *their* cookie. This is usually done by putting the cookie directly in the URL: `http://bank.com/?session=HACKER_COOKIE_123`.
3.  **The Catch:** You click the link, go to the bank, and log in with your username and password. 
4.  **The Fixation:** The poorly designed website sees that you successfully logged in. Instead of giving you a brand new, secure cookie, it just says, "Okay, I'll attach John Doe's identity to the cookie you gave me: `HACKER_COOKIE_123`."
5.  **The Takeover:** The hacker is sitting at their computer. They refresh their page. Because they already have the `HACKER_COOKIE_123` cookie in their browser, the bank instantly logs them into your account.

**Where to Look (Golden Points):**
*   **URL Tokens:** Look for websites that pass session IDs in the URL bar (e.g., `?PHPSESSID=...`). This is a massive red flag.
*   **Login Process:** Using a proxy, intercept your login request. Look at your cookie *before* you log in, and look at it *after* you log in. If the cookie value didn't change, the site is highly vulnerable to fixation.

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
