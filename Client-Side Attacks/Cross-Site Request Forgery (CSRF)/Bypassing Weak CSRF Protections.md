# Bypassing Weak CSRF Protections

Sometimes developers try to implement CSRF tokens, but make logical mistakes that allow hackers to bypass them entirely.

1.  **Ignoring Missing Tokens:** The server checks the token if it's there, but if the hacker deletes the `csrf_token` parameter entirely, the server assumes it's fine and processes the request anyway.
2.  **Method Switching:** The server only checks for tokens on `POST` requests. A hacker intercepts the request, changes the word `POST` to `GET`, puts the parameters in the URL, and bypasses the check.
3.  **Token Pooling (Not tied to session):** The server checks if the token is valid, but forgets to check *who* it belongs to. The hacker logs into their own account, gets a valid token, and puts their token into the payload sent to the victim. The server sees a valid token and allows the attack.

**Where to Look (Golden Points):**
*   **The "Remove and Send" Test:** When testing a form, try deleting the CSRF token parameter entirely using a proxy. See if the request still succeeds.
*   **The "Method Swap" Test:** Change the HTTP method from POST to GET and see if the action still executes.
*   **The "Token Swap" Test:** Get a token from a low-privileged account and try to use it to submit a form on an admin account.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
