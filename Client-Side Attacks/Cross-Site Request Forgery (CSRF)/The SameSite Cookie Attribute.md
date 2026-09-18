# The SameSite Cookie Attribute

`SameSite` is a modern security feature built into browsers that acts as a massive shield against CSRF attacks.

Historically, browsers were very eager to send your cookies everywhere. If you were on `evil.com` and a script made a request to `bank.com`, the browser happily attached your `bank.com` cookies.

When developers add the `SameSite` attribute to a cookie, they put a leash on it.
*   **SameSite=Strict:** The browser will *never* send the cookie unless you are physically navigating within `bank.com`. This kills CSRF entirely, but can be annoying (if you click a link to your bank from an email, you'll have to log in again).
*   **SameSite=Lax:** (The modern default). The browser will only send the cookie if you are navigating to the site directly (like clicking a regular link). It absolutely refuses to send the cookie if `evil.com` tries to submit a hidden form (POST request) in the background. 

**Where to Look (Golden Points):**
*   **Browser Storage:** Check the cookies in your browser's developer tools. Look at the `SameSite` column. If it says "None," the site relies entirely on CSRF tokens for protection. If it says "Lax" or "Strict," standard CSRF is heavily mitigated.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
