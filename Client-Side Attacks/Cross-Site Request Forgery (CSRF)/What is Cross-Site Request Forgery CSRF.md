# What is Cross-Site Request Forgery (CSRF)?

CSRF is an attack that tricks your web browser into taking an action on a website without your permission. 

It works by exploiting how browsers handle logins. When you log into your bank, your browser saves a session cookie. As long as that tab is open (or the cookie is valid), the bank trusts your browser. 

A hacker creates a malicious website. If they can trick you into visiting their malicious website while you are still logged into your bank in another tab, the malicious website can silently send a "transfer money" command to your bank. 

Because the request comes from *your* browser, the browser automatically attaches your bank cookie. The bank sees the cookie, thinks you genuinely requested the transfer, and moves the money to the hacker.

**Where to Look (Golden Points):**
*   **Account Settings:** Forms that change your password, email address, or security questions.
*   **Financial Actions:** Endpoints for transferring funds, buying items, or updating credit card details.
*   **Admin Panels:** Look for actions like "Add New User" or "Delete Account."

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
